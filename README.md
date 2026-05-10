function login(user, password) {
    if(user == "admin" && password == "12345"){
        console.log("Login Success")
    }
    else{
        console.log("Invalid Login")
    }
}

var data = eval("2 + 2")

function fetchUser(id){
    fetch("http://api.example.com/user/" + id)
    .then((res) => res.json())
    .then((data)=>{
        console.log(data)
    })
}

login("admin","12345")
