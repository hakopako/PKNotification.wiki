## simple alert 

title, message and dissmiss button

```swift 
PKNotification.alert(
    title: "Success !!",
    message: "Foooooooooooooo\nDisplay this default style pop up view.\nBaaaaaar",
    items: nil,
    cancelButtonTitle: "O K",
    tintColor: nil)
```

## optional alert 

title, message, dissmiss button and other buttons with actions

```swift
// create button 
let foo:PKButton = PKButton(title: "Foo",
                            action: { (messageLabel, items) -> Bool in
                                        NSLog("Foo is clicked.")
                                        return true
                            },
                            fontColor: UIColor(red: 0, green: 0.55, blue: 0.9, alpha: 1.0),
                            backgroundColor: nil)

// call alert
PKNotification.alert(
    title: "Notice",
    message: "Foooooooooooooo\nDisplay this default style pop up view.\nBaaaaaar",
    items: [foo],
    cancelButtonTitle: "Cancel",
    tintColor: nil)
```

## with UITextField alert 

ex. login form

```swift
// init textfields
let email:UITextField = UITextField()
email.placeholder = "email@host.com"
let passwd:UITextField = UITextField()
passwd.placeholder = "password"

// create login button
let foo:PKButton = PKButton(title: "Login",
    action: { (messageLabel, items) -> Bool in
        let tmpEmail: UITextField = items[0] as UITextField //items index number
        let tmpPassed: UITextField = items[1] as UITextField //items index number
        
        if (tmpEmail.text == "" || tmpPassed.text == ""){
            messageLabel?.text = "sorry, please check email and pass again."
            return false
        }
        return true
    },
    fontColor: UIColor(red: 0, green: 0.55, blue: 0.9, alpha: 1.0),
    backgroundColor: nil)

// call alert
PKNotification.alert(
    title: "Login",
    message: "Welcome to example.\nThis is a simple login form.",
    items: [email, passwd, foo],
    cancelButtonTitle: "Cancel",
    tintColor: nil)

```



## custom

```swift
PKNotification.alertWidth   //CGFloat 
PKNotification.alertMargin  //CGFloat
PKNotification.alertTitleFontColor    //UIColor
PKNotification.alertTitleFontStyle    //UIFont
PKNotification.alertMessageFontColor  //UIColor
PKNotification.alertMEssageFontStyle  //UIFont
PKNotification.alertButtonFontColor   //UIColor
PKNotification.alertBackgroundColor   //UIColor
PKNotification.alertCornerRadius      //CGFloat

```
