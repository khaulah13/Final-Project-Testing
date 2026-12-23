| Command                     | Target                                                              | Value                  |
| :-------------------------- | :------------------------------------------------------------------ | :--------------------- |
| open                        | http://readsphere.com:8000/logout                                   |                        |
| open                        | http://readsphere.com:8000/login                                    |                        |
| type                        | id=email                                                            | info@pelitalibrary.com |
| type                        | id=password                                                         | READ_56054406_SPHERE   |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                         |                        |
| verifyElementPresent        | xpath=//p[normalize-space()='TOTAL STUDENTS']                       |                        |
| open                        | http://pelita.readsphere.com:8000/admin/settings                    |                        |
| storeAttribute              | xpath=(//img)[1]@src                                                | logoBefore             |
| pause                       | 20000                                                               |                        |
| clickAndWait                | xpath=//form[contains(@action,'customize')]//button[@type='submit'] |                        |
| verifyTextPresent           | The logo field must be an image.                                    |                        |
| captureEntirePageScreenshot | S5-B4-R1.png                                                        |                        |
| verifyAttribute             | xpath=(//img)[1]@src                                                | ${logoBefore}          |
| open                        | http://pelita.readsphere.com:8000/admin/settings                    |                        |
| pause                       | 20000                                                               |                        |
| clickAndWait                | xpath=//form[contains(@action,'customize')]//button[@type='submit'] |                        |
| verifyTextPresent           | The logo field must not be greater than 2048 kilobytes.             |                        |
| captureEntirePageScreenshot | S5-B4-R2.png                                                        |                        |
| verifyAttribute             | xpath=(//img)[1]@src                                                | ${logoBefore}          |
