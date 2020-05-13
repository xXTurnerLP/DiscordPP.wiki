# **Basic API Docs**: 
## _(i will make a proper one once ( if ) i finish the project)_

***

Class **GetRequest:** <br>
* **(constructor)** - Links the object returned from `GetRequest::GetData()` to an internal buffer.<br>
_**@param(FILE\* temp_pSTDOUT)**_ | This is temporary, for debugging! stdout object in order to write to the console stream from the library (.lib).<br><br>


* **(destructor)** - Deallocates the object returned from `GetRequest::GetData()`<br><br>


* **RESPONSE SendRequest(Address szURI, Port nPort = 443)** - Sends a GET request to the address supplied by `szURI` via HTTP/2.0<br>
_**@param(Address szURI)**_ | Pointer to a cstring. ex: 'discord.com'.<br>
_**@param(Port nPort = 443)**_ | The port the request is going to be send on. Should leave it default mostly.<br>
_**@return(signed number)**_ | Returns the [HTTP Response Code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) if the request was successful, if not returns **0** for `Ivalid URI` and **-1** for `SSL Certificate Error`<br>
_**@type(Address)**_ | `typedef const char* Address`<br>
_**@type(Port)**_ | `typedef short Port`<br><br>


* **bool AddHeader(HeaderType Header, HeaderValue szValue)** | Adds custom header to the request.<br>
_**@param(HeaderType Header)**_ | Enum type, of the header name. ex: 'HeaderType::User_Agent'<br>
_**@param(HeaderValue szValue)**_ | This is constant cstring which is the value of the header specified by `Header`<br>
_**@return(boolean true|false)**_ | If the function succeeds the return value is `true`, if it `fails` (internal error) its false. (should be always `true`)<br>
_**@type(HeaderType)**_ | `enum class HeaderType : char`<br>
_**@type(HeaderValue)**_ | `typedef const char* HeaderValue`<br><br>


* **const char\* GetData()** | Returns the pointer to the internal `char*` buffer.<br>
_**@return(string cstring)**_ | Returns `char*` pointer to the internal buffer. ex: 'printf("Data:%s\n", GetData())', 'std::cout << "Data" << GetData() << std::endl'. _GetData() should be used as object.GetData(), this is only an example._<br><br>