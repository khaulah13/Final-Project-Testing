| Command                     | Target                                                      | Value             |
| :-------------------------- | :---------------------------------------------------------- | :---------------- |
| open                        | http://readsphere.com:8000/logout                           |                   |
| open                        | http://readsphere.com:8000/login                            |                   |
| type                        | id=email                                                    | admin@gmail.com   |
| type                        | id=password                                                 | admin12345        |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                 |                   |
| open                        | http://readsphere.com:8000/landlord/tenants                 |                   |
| click                       | xpath=//button[@data-modal-target='add-modal']              |                   |
| pause                       | 1000                                                        |                   |
| type                        | id=name                                                     | Perpustakaan BV10 |
| type                        | id=email                                                    | bv10@kampus.ac.id |
| select                      | id=subscription                                             | label=Free        |
| type                        | id=subdomain                                                | abcdefghij        |
| clickAndWait                | xpath=//div[@id='add-modal']//button[@type='submit']        |                   |
| verifyTextPresent           | Tenant registered successfully!                             |                   |
| verifyElementPresent        | xpath=//td[normalize-space()='abcdefghij']                  |                   |
| click                       | xpath=//button[@data-modal-target='add-modal']              |                   |
| pause                       | 1000                                                        |                   |
| type                        | id=name                                                     | Perpustakaan BV11 |
| type                        | id=email                                                    | bv11@kampus.ac.id |
| select                      | id=subscription                                             | label=Free        |
| type                        | id=subdomain                                                | abcdefghijk       |
| clickAndWait                | xpath=//div[@id='add-modal']//button[@type='submit']        |                   |
| verifyTextPresent           | The subdomain field must not be greater than 10 characters. |                   |
| verifyElementNotPresent     | xpath=//td[normalize-space()='abcdefghijk']                 |                   |
| captureEntirePageScreenshot | S1-B3-tenants.png                                           |                   |
