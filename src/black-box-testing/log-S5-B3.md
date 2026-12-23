| Command                     | Target                                                                | Value                  |
| :-------------------------- | :-------------------------------------------------------------------- | :--------------------- |
| open                        | http://readsphere.com:8000/logout                                     |                        |
| open                        | http://readsphere.com:8000/login                                      |                        |
| type                        | id=email                                                              | info@pelitalibrary.com |
| type                        | id=password                                                           | READ_56054406_SPHERE   |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                           |                        |
| verifyElementPresent        | xpath=//p[normalize-space()='TOTAL STUDENTS']                         |                        |
| open                        | http://pelita.readsphere.com:8000/admin/dashboard                     |                        |
| verifyText                  | xpath=//p[normalize-space()='TOTAL STUDENTS']/following-sibling::p[1] | regexp:^\s*2\s*$       |
| verifyText                  | xpath=//p[normalize-space()='BOOKS']/following-sibling::p[1]          | regexp:^\s*1\s*$       |
| verifyText                  | xpath=//p[normalize-space()='BOOKS BORROWED']/following-sibling::p[1] | regexp:^\s*2\s*$       |
| verifyText                  | xpath=//p[normalize-space()='BOOKS RETURNED']/following-sibling::p[1] | regexp:^\s*1\s*$       |
| captureEntirePageScreenshot | S5-B3-dashboard.png                                                   |                        |
| click                       | xpath=//button[normalize-space()='Generate Reports']                  |                        |
| pause                       | 3000                                                                  |                        |
