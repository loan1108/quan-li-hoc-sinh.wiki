Welcome to the quan-li-hoc-sinh wiki!
LOGIN SCREEN
1.HTML FILE
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SMAS</title>
    <script src="https://kit.fontawesome.com/927b705043.js" crossorigin="anonymous"></script>
    <link rel="stylesheet" href="style.css">
   
</head>

<body>
    <div id="login-screen">
        <div >
            <div id="logo">
                <img src="../assets/icon-logo.png">
            </div>
            <h1>HỆ THỐNG QUẢN LÝ NHÀ TRƯỜNG</h1>
            <h4>Đăng nhập</h4>
            <form action="#">
                <p class="user-infor">
                    <span id="human-icon"><i class="fa-solid fa-user"></i></span>
                    <input type="text" id="user-name" placeholder="Tên đăng nhập">
                </p>
                
                <p class="user-infor">
                    <span id="passWord-icon"><i class="fa-solid fa-lock"></i></span>
                    <input type="password" id="pass-word" placeholder="Mật khẩu">
                </p>
                <p id="error-message"></p>
                <p>
                    <input type="checkbox" id="hidden-pw">
                    <label for="hidden-pw">Hiển thị mật khẩu</label>
                    <a href="#" id="forget-pw">Quên mật khẩu</a>
                </p>
                <button type="button" id="login-btn">Đăng nhập</button>

            </form>
            <div id="download-app">
                <button type="button" class="store" id="app-store">
                    <span><i class="fa-brands fa-apple"></i></span>
                    <span>Tải App trên App Store</span>
                </button>
                <button type="button" class="store" id="google-play">
                    <span><i class="fa-brands fa-google-play"></i></span>
                    <span>Tải App trên App Store</span>
                </button>

            </div>
        </div>
        <div id="footer">
            <div id="support"><i class="fa-solid fa-headset"></i></div>
            <div>
                <p>TƯ VẤN VÀ HỖ TRỢ</p>
                <P>18008000</P>
                <P>Nhánh 2 (miễn phí)</P>
            </div>
        </div>
    </div>
    <script src="main.js"></script>
</body>

</html>

2. CSS FILE
#login-screen {
    text-align: center;
    width: 800px;
    margin: auto;
    margin-top: 100px;
}

.user-infor {
    width: 200px;
    height: 30px;
    border: 1px solid;
    padding: 5px;
    text-align: center;
    border-radius: 20px;
    padding-left: 20px;
    background-color: lightgray;
    margin: auto;
    margin-top:20px;
}

.user-infor input {
    border: none;
    margin-left: 5px;
    height: 100%;
    outline: none;
    background-color: lightgray;

}
#error-message{
    height: 25px;
    display:none;
    width: 310px;
    margin: auto;
    margin-top: 20px;
}
#forget-pw {
    border-left: 1px solid black;
    padding-left: 5px;
    text-decoration: none;
    color:lightgray;
    
}

#login-btn {
    width: 200px;
    background-color: orange;
    color: aliceblue;
    border: none;
    border-radius: 9px;
    height: 35px;
}

.store {
    display: flex;
    justify-content: center;
    width: 120px;
    align-items: center;
    border: 2px solid rgb(121, 191, 248);
    margin-top: 20px;
    margin-right: 20px;
    border-radius: 10px;
}

.fa-brands {
    font-size: 20px;
    margin-right: 5px;
}

#download-app {
    display: flex;
    justify-content: center;

}

#footer {
    display: flex;
    justify-content: center;
    margin-top: 40px;
    align-items: center;
    background-color: lightgray;
}

#support {
    margin-right: 50px;
    font-size: 35px;

}

3. FILE JS
let errorMessage = document.getElementById("error-message");
let passWord = document.getElementById("pass-word");
let userName = document.getElementById("user-name");
//Hidden password
function hidePassword(){
    if(passWord.type=="password"){
        passWord.type = "text";
    }else{
        passWord.type = "password";
    }

}
document.getElementById("hidden-pw").addEventListener("click",hidePassword);
//Check username & password
function checkUser() {
    let userName = document.getElementById("user-name").value;
    let passWord = document.getElementById("pass-word").value;
    // userName = userName.value ;
    // passWord = passWord.value ;
    if(userName == "" || passWord == ""){
        errorMessage.style.color ="red"
        errorMessage.style.display = "block";
        errorMessage.innerText="Tên đăng nhập và mật khẩu là bắt buộc"

    }else if (userName == "loan_1108" && passWord == "qawsedrf"){
        alert("Đăng nhập thành công"); 
        navigatePage();
    }else if(userName != "loan_1108"){
        errorMessage.style.color ="red"
        errorMessage.style.display = "block";
        errorMessage.innerText="Tên đăng nhập sai. Vui lòng nhập lại"

    }else{
        errorMessage.style.color ="red"
        errorMessage.style.display = "block";
        errorMessage.innerText="Mật khẩu sai. Vui lòng nhập lại"
    }
}
function navigatePage(){
    location.href = "#"
}
document.getElementById("login-btn").addEventListener("click",checkUser)
//Move to download app 
function downloadApp(){
    if(this.id=="app-store"){
        location.href = "https://apps.apple.com/vn/app/smas/id1434178665?l=vi"
    }else{
        location.href = "https://play.google.com/store/apps/details?id=com.viettel.smasplus&hl=vi"
    }
    
}
document.getElementById("app-store").addEventListener("click",downloadApp);
document.getElementById("google-play").addEventListener("click",downloadApp);

RESET PASSWORD
1.HTML FILE
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cấp lại mật khẩu</title>
    <script src="https://kit.fontawesome.com/927b705043.js" crossorigin="anonymous"></script>
    <link rel="stylesheet" href="style.css">
   
</head>

<body>
    <div id="reset-screen">
        <div >
            <div id="logo">
                <img src="../assets/icon-logo.png">
            </div>
            <h1>HỆ THỐNG QUẢN LÝ NHÀ TRƯỜNG</h1>
            <h4>Cấp lại mật khẩu</h4>
            <form action="#">
                <p class="user-infor">
                    <span id="human-icon"><i class="fa-solid fa-user"></i></span>
                    <input type="text" id="user-name" placeholder="Tên đăng nhập">
                </p>
                
                <p class="user-infor">
                    <span id="passWord-icon"><i class="fa-solid fa-lock"></i></span>
                    <input type="text" id="phone-number" placeholder="Số điện thoại">
                </p>
                <p class ="user-infor" id="otp">
                    <input id="otp-input"type="text" placeholder="Mã xác thực">
                    <span id="otp-number"></span>
                </p>
                <h4 id="error-message">Hệ thống sẽ cấp lại mật khẩu cho Thầy/ Cô qua số điện thoại đăng kí.</h4>
                <button type="button" id="reset-btn">Cấp lại mật khẩu</button>
                <button type="button" id="return-btn">Quay lại</button>
            </form>
        </div>
        <div id="footer">
            <div id="support"><i class="fa-solid fa-headset"></i></div>
            <div>
                <p>TƯ VẤN VÀ HỖ TRỢ</p>
                <P>18008000</P>
                <P>Nhánh 2 (miễn phí)</P>
            </div>
        </div>
    </div>
    <script src="main.js"></script>
</body>

</html>

2.CSS FILE
#reset-screen {
    text-align: center;
    width: 800px;
    margin: auto;
    margin-top: 100px;
}

.user-infor {
    width: 200px;
    height: 30px;
    border: 1px solid;
    padding: 5px;
    text-align: center;
    border-radius: 20px;
    padding-left: 20px;
    background-color: lightgray;
    margin: auto;
    margin-top:20px;
}

.user-infor input {
    border: none;
    margin-left: 5px;
    height: 100%;
    outline: none;
    background-color: lightgray;

}
#otp{
    background-color: white;
    border-color:lightgray;
}

#otp-input{
    width:50%;
    margin-right:0px;
    background-color: white;
}
#error-message{
    height: 25px;
    width: 310px;
    margin: auto;
    margin-top: 20px;
    margin-bottom:20px;
    color:green;
}
#forget-pw {
    border-left: 1px solid black;
    padding-left: 5px;
    text-decoration: none;
    color:lightgray;
    
}

#reset-btn,#return-btn {
    width: 200px;
    background-color: orange;
    color: aliceblue;
    border: none;
    border-radius: 9px;
    height: 35px;
}

#footer {
    display: flex;
    justify-content: center;
    margin-top: 40px;
    align-items: center;
    background-color: lightgray;
}

#support {
    margin-right: 50px;
    font-size: 35px;

}
3. js file 
function generateOTP() {
    let string = `0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`;
    let OTP = '';
    let len = string.length;
    for (let i = 0; i < 6; i++) {
        OTP += string[Math.floor(Math.random() * len)];
    }
    return OTP;
}


