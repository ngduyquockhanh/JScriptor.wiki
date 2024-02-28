**Version < 2.02**
# Mofidy the url parameter in request
To modify url parameter:
1. You must get url parameter from path by using path() method
2. After get url parameter, modify it, build new path and pass it to withPath() method
**Script:**
```JS
path = jsrequest.path();
path = path.substring(2, path.length);
paramPairs = path.split('&');
params = []
for (var i = 0; i < paramPairs.length; i++) {
 var param = paramPairs[i].split('=');
 params.push({"name" : param[0], "value": param[1]});
}
params[0].value = "modified";
new_path = "/?" + params[0].name + "=" + params[0].value;
jsresult.request= jsrequest.withPath(new_path);
jsresult;
```

**Result:**

Original request:

![image](https://github.com/ngduyquockhanh/JScriptor/assets/87865134/79840fd0-409e-4390-99ac-f0921d0643e2)

Modified request:

![image](https://github.com/ngduyquockhanh/JScriptor/assets/87865134/5d8586a3-5bc4-421c-bcd1-767294c41a15)



# Modify the body parameter in request
- Like script above
**Script:**
```Javascript
body = jsrequest.bodyToString();
paramPairs = body.split('&');
params = []
for (var i = 0; i < paramPairs.length; i++) {
 var param = paramPairs[i].split('=');
 params.push({"name" : param[0], "value": param[1]});
}
params[0].value = "modified";
new_body = params[0].name + "=" + params[1].value;
jsresult.request= jsrequest.withBody(new_body);
jsresult;

```
**Result:**

Original request:

![image](https://github.com/ngduyquockhanh/JScriptor/assets/87865134/4e512fca-dbac-4d5f-befa-2f842d8e51ec)


Modified request:

![image](https://github.com/ngduyquockhanh/JScriptor/assets/87865134/8ef9be40-da26-4f15-83cf-84164bff07a3)


# Modify the json body in request
**Script:**
```Javascript
body = jsrequest.bodyToString();
json_body = JSON.parse(body);
json_body.a = 2;
new_raw_body = JSON.stringify(json_body);
jsresult.request= jsrequest.withBody(new_raw_body);
jsresult;

```

**Result:**

Original request:

![image](https://github.com/ngduyquockhanh/JScriptor/assets/87865134/84474b24-a83b-4e73-b195-813fe9dbe1ab)


Modified response:

![image](https://github.com/ngduyquockhanh/JScriptor/assets/87865134/f757e348-1fb8-48e8-861f-52aab865c56e)


# Modified path, header and body in 1 request
**Script:**
```Javascript
modified_request = jsrequest.withPath("/hash");
modified_request = modified_request.withHeader("Hash", "123");
modified_request = modified_request.withBody("c=2");

jsresult.request= modified_request;
jsresult;
```


**Result:**

Original request:

![image](https://github.com/ngduyquockhanh/JScriptor/assets/87865134/41fa85ed-a0e4-40d5-b889-ea2c589a5f71)


Modified request:

![image](https://github.com/ngduyquockhanh/JScriptor/assets/87865134/707ace2a-922a-44b2-8f33-a4afb4947c2f)






