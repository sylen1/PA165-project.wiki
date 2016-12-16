## List all hotels
  
**page:** page number, starting with 0  
**size:** size of the page  
```
GET http://localhost:8080/pa165/rest/hotel/list?page={page}&size={size}
```
for example
```
curl 'http://localhost:8080/pa165/rest/hotel/list?page=0&size=10'
```

## Find hotels by city
**city:** name of city (case sensitive!)
```
GET http://localhost:8080/pa165/rest/hotel/by_city?city={city}
```
for example
```
curl 'http://localhost:8080/pa165/rest/hotel/by_city?city=Dubai'
```
  
  
## Get hotel by id
```
GET http://localhost:8080/pa165/rest/hotel/by_id/{id}
```
for example
```
curl 'http://localhost:8080/pa165/rest/hotel/by_id/1'
```

## Get hotel by name
**name:** name of the hotel (case sensitive!)
```
GET http://localhost:8080/pa165/rest/hotel/by_name?name={name}
```
for example
```
curl 'http://localhost:8080/pa165/rest/hotel/by_name?name=Plaza'
```

## Update hotel
**id:** id of the hotel  
requires **Content-Type: application/json** in header
```
PUT http://localhost:8080/pa165/rest/hotel/update/{id}
```
for example
```
curl -X PUT http://localhost:8080/pa165/rest/hotel/update/1
```
for example
```
curl -X PUT http://localhost:8080/pa165/rest/hotel/update/1 -d '{"name": "xxx",  "city": "xxx",  "street": "xxx",  "streetNumber": "xxx",  "email": "x@x.x",  "phoneNumber": "xxx", "rooms": []}' --header "Content-Type: application/json"

```
hotel json:
```
{
  "name": "xxx",
  "city": "xxx",
  "street": "xxx",
  "streetNumber": "xxx,
  "email": "x@x.x",
  "phoneNumber": "xxx"
}
```


## Create hotel
requires **Content-Type: application/json** in header
```
POST http://localhost:8080/pa165/rest/hotel/create
```
for example
```
curl -X POST http://localhost:8080/pa165/rest/hotel/create -d '{"name": "xxx",  "city": "xxx",  "street": "xxx",  "streetNumber": "xxx",  "email": "x@x.x",  "phoneNumber": "xxx", "rooms": []}' --header "Content-Type: application/json"

```
hotel json:
```
{
  "name": "xxx",
  "city": "xxx",
  "street": "xxx",
  "streetNumber": "xxx,
  "email": "x@x.x",
  "phoneNumber": "xxx",
  "rooms": []
}
```


