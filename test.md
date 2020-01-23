# Code Implementation
A command line applicative has been implemented in Python. As per functional requirements, once the application is launched, the generic user options are listed and a user input is expected. 
The connection to the MongoDB database is handled by class Connect, which exposes first of all a method for setting up the connection:
```
def __init__(self):
        self.myclient = pymongo.MongoClient("mongodb://localhost:27017/")
        self.db=self.myclient['tripbooking'] 
```
It also exposes methods for:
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


Different functionalities are offered depending on the current user. In this document we will analyse the commands per user profile in the following order:
* Generic user
* Admin
* Scraper

## Generic User
Once a valid option is entered, a connection to MongoDB is set up through class _Connect_,  Each time an option is selected, through the instance of the connection the corresponding method is invoked. A lazy strategy is implemented, as the 

* **login**: method _manageLogin_ is invoked. The user is required to enter the appropriate credentials to log in as either the _admin_ or the _scraper_. The correctness of the inserted information is checked by querying on the _users_ collection.
```
res = db.user.count_documents({"Username": username, "Password": pw})
```
If the value of _res_ is >0, then the user login request is put through. The password is taken in input with _getpass_ method from _getpass_ library.

If the user has logged in as the admin, the administration command list is shown, with all the options unavailable to the generic user; it is also made possible to logout.

* **find hotel**: the method _findHotel_ is invoked. The user is required to enter the name of the desired hotel; a correctness check is operated and the request is put through only if the hotel is actually present in the system; otherwise, it is possible to return to the main menu by entering 'exit'. 

The information regarding the structure is retrieved from the database and is screen-printed.
```
hotels = db.hotel.find({"Name": name})
```

* **list nations**: the nations of the hotels that have been scraped are screen-printed. They are retrieved by the following:

```
nations=db.hotel.distinct("NationID")
```
which selects all the different values taken by field 'NationID' in the hotel collections, if present.

* **find reviewer**: the user is required to enter the username of the reviewer whose information he or she are interested in. If a valid username is entered (that is, one corresponding to a reviewer actually present in the _reviewer_ collection), then the numeric ids of the reviewer's reviews are retrieved:

```
doc_list = db.reviewer.find_one({"Name": name}, {"Reviews": 1, "_id": 0})  
```
and the corresponding reviews are retrieved from the _hotel_ collection, as the corresponding reviews are embedded in the hotel document. They are retrieved by the numeric id and by the name of the reviewer (even though just the numeric id would be sufficient).

```
if doc_list != None:
       rew_list = [int(item) for item in doc_list["Reviews"]]
       for rew in rew_list:
              coll = db.hotel.find_one({"Reviews._id": rew, "Reviews.Name": name})
              print(coll)
       return
```        
* **statistics**
* **analytics**

## Admin
In addition to all the commands available to him/her as a generic user, the admin may also:

* **delete nation**: the admin is asked for the name of the nation to be deleted. If the input _choice_ corresponds to a nation actually present in the DB, then for each city of the nation, the hotels present in that city are retrieved
``` 
hotel_to_delete = db.hotel.find({"City": city}, {"Reviews": 1, "_id": 0}
``` 
and for each hotel, the corresponding reviews (whose id are in a _rew_num_ list):
```
db.reviewer.update({}, {"$pull": {"Reviews": {"$in": rew_num}}}, {"multi": "true"})
``` 
Finally, both all the hotels whose "Nation" value is _choice_ and the selected _choice_ nation are moved respectively from the _hotel_ and the _nation_ collections:
```
db.hotel.remove({"Nation": choice})
db.nation.remove({"Name": choice})
```
* **delete hotel**: the admin is asked for the name of the hotel to be removed. If the input corresponds to the value of the "Name" field of an hotel actually present in the _hotel_ collection, then all the numeric ids of the hotel's reviews are retrieved so that each one of them could be removed from the corresponding author's "Reviews" field in the reviewer collection. 
Finally, the hotel is removed from the hotel collection.
* delete city: after the admin has given in input the name of the city to be deleted, all the hotel ids and the ids of the corresponding reviews are collected in order for them to be removed.
```
db.hotel.update({}, {"$pull": {"_id": {"$in": hot_num}}})
db.nation.update({}, {"$pull": {"Cities.cityName": choice}})
db.reviewer.update({}, {"$pull": {"Reviews": {"$in": rew_to_delete}}}, {"multi": "true"})
```
* **delete reviewer**: after giving in input a valid reviewer's name, his/her reviews are removed from the hotels he/she has reviewed in the _hotel_ collection and the reviewer is removed from the _reviewer_ collection.
```
db.hotel.update({}, {"$pull": {"Reviews.Reviewer": choice}}, {"multi": "true"})  
db.reviewer.remove({"Name": choice})
```
* **find user**: as already logged, no further authentication is required: the admin chooses whether to view the credentials of the selected user (admin/scraper):
```
res = db.user.find({"Username": user}, {"_id": 0})
```
or to update the password for the selected user:
```
pw=getpass()
...
db.user.update({"Username": user}, {"$set": {"Password": pw}})
```

