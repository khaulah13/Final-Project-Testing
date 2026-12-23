| Command                     | Target                                                                           | Value                |
| :-------------------------- | :------------------------------------------------------------------------------- | :------------------- |
| open                        | http://readsphere.com:8000/logout                                                |                      |
| open                        | http://readsphere.com:8000/login                                                 |                      |
| type                        | id=email                                                                         | bv10@kampus.ac.id    |
| type                        | id=password                                                                      | READ_71245079_SPHERE |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                                      |                      |
| open                        | http://abcdefghij.readsphere.com:8000/admin/dashboard                            |                      |
| verifyElementPresent        | xpath=//a[@data-modal-target='pro-modal']                                        |                      |
| click                       | xpath=//a[@data-modal-target='pro-modal']                                        |                      |
| pause                       | 1000                                                                             |                      |
| type                        | id=amount                                                                        | 499                  |
| clickAndWait                | xpath=//div[@id='pro-modal']//button[@type='submit']                             |                      |
| verifyTextPresent           | The amount field must be at least 500.                                           |                      |
| verifyElementPresent        | xpath=//a[@data-modal-target='pro-modal']                                        |                      |
| click                       | xpath=//a[@data-modal-target='pro-modal']                                        |                      |
| pause                       | 1000                                                                             |                      |
| type                        | id=amount                                                                        | 500                  |
| clickAndWait                | xpath=//div[@id='pro-modal']//button[@type='submit']                             |                      |
| verifyTextPresent           | Subscription upgraded to pro.                                                    |                      |
| verifyElementNotPresent     | xpath=//a[@data-modal-target='pro-modal']                                        |                      |
| open                        | http://abcdefghij.readsphere.com:8000/admin/settings                             |                      |
| runScript                   | document.getElementById('color_hex').value='#1D4ED8'                             |                      |
| clickAndWait                | xpath=//form[contains(@action,'customize')]//button[@type='submit']              |                      |
| verifyTextPresent           | Settings updated successfully.                                                   |                      |
| refresh                     |                                                                                  |                      |
| verifyEval                  | window.getComputedStyle(document.getElementById('logo-sidebar')).backgroundColor | rgb(29, 78, 216)     |
| captureEntirePageScreenshot | S5-B2-settings.png                                                               |                      |
