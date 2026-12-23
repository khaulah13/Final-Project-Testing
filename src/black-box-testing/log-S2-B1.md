| Command                     | Target                                            | Value                  |
| :-------------------------- | :------------------------------------------------ | :--------------------- |
| open                        | http://readsphere.com:8000/logout                 |                        |
| open                        | http://readsphere.com:8000/login                  |                        |
| type                        | id=email                                          | info@pelitalibrary.com |
| type                        | id=password                                       | READ_56054406_SPHERE   |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']       |                        |
| verifyTextPresent           | Login successful!                                 |                        |
| verifyLocation              | http://pelita.readsphere.com:8000/admin/dashboard |                        |
| verifyElementPresent        | xpath=//p[normalize-space()='TOTAL STUDENTS']     |                        |
| captureEntirePageScreenshot | S2-B1-dashboard.png                               |                        |
