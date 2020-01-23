# Code Implementation
A command line applicative has been implemented in Python. As per functional requirements, once the application is launched, the generic user options are listed and a user input is expected. 

## connect.py 
The connection to the MongoDB database is handled by class Connect, which exposes first of all a method for setting up the connection:
```
def __init__(self):
        self.myclient = pymongo.MongoClient("mongodb://localhost:27017/")
        self.db=self.myclient['tripbooking'] 
```
Among the others also exposes methods for:
* deleting all the hotels in the database located in a specific city
```
    def deleteCityFromDB(self,nation,city):
        return self.db.hotel.delete_many({"nation":nation,"city":city})
```
* deleting all the hotels named in the same way and located in the same nation (!!! DA RICONTROLLARE)
```   
    def deleteHotelFromDB(self,nation,hotel):
        return self.db.hotel.delete_many({"nation":nation,"name":hotel})
```   
* deleting all the hotels located in a specific nation
```       
    def deleteNationFromDB(self,entityName):
        self.db.hotel.delete_many({"nation":entityName})
        self.db.Nation.delete_one({"name":entityName})
``` 
* deleting a specific reviewer from the list of the reviewers in a specific nation
```              
    def deleteReviewerOnNationFromDB(self,nationName,reviewerName):
        self.db.Nation.update_one({"name":nationName},{"$pull":{"reviewers":reviewerName}})
``` 
* deleting a review of an hotel, given its name, the nation it is located in and the specifics about the review (reviewer's name, month, year and text of the review)
```  
    def deleteReviewOnHotelFromDB(self,nationName,hotelName,reviewer,month,year,text):
        return self.db.hotel.update_one({"nation":nationName,"name":hotelName},{"$pull":{"reviewList":{"reviewer":reviewer,"month":month,"year":year,"text":text}}})
```  
* finding an hotel given the name  
``` 
    def find_hotel(self,hotelName):
        return self.db.hotel.find({"name":hotelName})
``` 
* finding which nations are present in the system
```     
    def find_nations(self):
        return self.db.Nation.find({},{"name":1,"_id":0})
```    
* find the number of cities per nation
```     
    def find_citiesWithCount(self,nationName):
        return self.db.hotel.aggregate([{"$match":{"nation":nationName}},{"$group":{"_id":"$city","count":{"$sum":1}}}])
```    
* return all the hotels located in a specific city
```
    def hotelOnCity(self,nationName,cityName):
        return self.db.hotel.find({"nation":nationName,"city":cityName},{"name":1,"_id":0})
```
* return all the hotels located in a specific nation        
```
    def hotelOnNation(self,nationName):
        return self.db.hotel.find({"nation":nationName},{"name":1,"_id":0})
```
* analytics for a specific city, through an _aggregated_ query returning the average evaluation values sorted in decreasing order:
```
    def getCityAnalytics(self,nation,city):
        return self.db.hotel.aggregate([{"$match":{"nation":nation,"city":city,"position":{"$ne":0.0},"cleanliness":{"$ne":0.0},"service":{"$ne":0.0},"qualityPrice":{"$ne":0.0}}},{"$group":{"_id":"null","averagePosition":{"$avg":"$position"},"averageCleanliness":{"$avg":"$cleanliness"},"averageService":{"$avg":"$service"},"averageQualityPrice":{"$avg":"$qualityPrice"}}},{"$project":{"_id":"!null","pool":[{"name":"averagePosition","value":"$averagePosition"},{"name":"averageCleanliness","value":"$averageCleanliness"},{"name":"averageService","value":"$averageService"},{"name":"averageQualityPrice","value":"$averageQualityPrice"}]}},
{"$unwind":"$pool"},
{"$sort":{"pool.value":-1}}])
```
* statistics for the hotels of a specific city:
```
    def getCityStatisticData(self,nationName,cityName,statisticType):
        dollarType="$"+statisticType  
        return self.db.hotel.aggregate([{"$match":{"nation":nationName,"city":cityName}},{"$group":{"_id":"null","noValutation":{"$sum":{"$cond":[{"$eq":[dollarType,0.0]},1,0]}},"lowValutation":{"$sum":{"$cond":[{"$and":[{"$gt":[dollarType,0.0]},{"$lte":[dollarType,4.0]}]},1,0]}},"averageValutation":{"$sum":{"$cond":[{"$and":[{"$gt":[dollarType,4.0]},{"$lte":[dollarType,7.0]}]},1,0]}},"highValutation":{"$sum":{"$cond":[{"$gt":[dollarType,7.0]},1,0]}}}}])


    def getNationStatisticData(self,nationName,statisticType):
        dollarType="$"+statisticType  
        return self.db.hotel.aggregate([{"$match":{"nation":nationName}},{"$group":{"_id":"null","noValutation":{"$sum":{"$cond":[{"$eq":[dollarType,0.0]},1,0]}},"lowValutation":{"$sum":{"$cond":[{"$and":[{"$gt":[dollarType,0.0]},{"$lte":[dollarType,4.0]}]},1,0]}},"averageValutation":{"$sum":{"$cond":[{"$and":[{"$gt":[dollarType,4.0]},{"$lte":[dollarType,7.0]}]},1,0]}},"highValutation":{"$sum":{"$cond":[{"$gt":[dollarType,7.0]},1,0]}}}}])
    
```
* statistics for the hotels of a specific city or nation _per month_:
```
    def monthCityStatistics(self,nationName,cityName):
        return self.db.hotel.aggregate([{"$match":{"nation":nationName,"city":cityName}},{"$unwind":"$reviewList"},{"$group":{"_id":"$reviewList.month","average":{"$avg":"$reviewList.vote"},"count":{"$sum":1}}}])

    def monthNationStatistics(self,entityName):
         return self.db.hotel.aggregate([{"$match":{"nation":entityName}},{"$unwind":"$reviewList"},{"$group":{"_id":"$reviewList.month","average":{"$avg":"$reviewList.vote"},"count":{"$sum":1}}}])
```
## graphConnection.py
This script contains class _GraphConnect_, handling the connection to the graph database:
```
self.driver=GraphDatabase.driver("bolt://localhost",auth=("neo4j","root"))
```
Running a query requiere the following pattern to be implemented:
```
        session=self.driver.session()
        session.run(deleteString)
        if(secondaryDelete!=""):
            session.run(secondaryDelete)
        session.close()
```

A _delete_ method is exposed, allowing to specify different delete operations:
* all the hotels in a specific nation or city, with two different queries specified as to remove even the isolated nodes
```
deleteString='MATCH(hotel:Hotel{nation:"'+name+'"})<-[r:TO]-(reviewer:Reviewer) DELETE hotel,r'
secondaryDelete='MATCH(hotel:Hotel{city:"'+name+'"}) DELETE hotel'
```
* a reviewer from the system;
```
deleteString='MATCH(hotel:Hotel)<-[r:TO]-(reviewer:Reviewer{name:"'+name+'"}) DELETE reviewer,r'
secondaryDelete='MATCH(reviewer:Reviewer{name:"'+name+'"}) DELETE reviewer'
```

