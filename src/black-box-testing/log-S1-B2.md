| Command                     | Target                                               | Value                  |
| :-------------------------- | :--------------------------------------------------- | :--------------------- |
| open                        | http://readsphere.com:8000/logout                    |                        |
| open                        | http://readsphere.com:8000/login                     |                        |
| type                        | id=email                                             | admin@gmail.com        |
| type                        | id=password                                          | admin12345             |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']          |                        |
| open                        | http://readsphere.com:8000/landlord/tenants          |                        |
| click                       | xpath=//button[@data-modal-target='add-modal']       |                        |
| pause                       | 1000                                                 |                        |
| type                        | id=name                                              | Perpustakaan Pelita    |
| type                        | id=email                                             | info@pelitalibrary.com |
| select                      | id=subscription                                      | label=Pro              |
| type                        | id=subdomain                                         | pelita                 |
| clickAndWait                | xpath=//div[@id='add-modal']//button[@type='submit'] |                        |
| verifyTextPresent           | Tenant registered successfully!                      |                        |
| verifyElementPresent        | xpath=//td[normalize-space()='pelita']               |                        |
| captureEntirePageScreenshot | S1-B2-tenants.png                                    |                        |
