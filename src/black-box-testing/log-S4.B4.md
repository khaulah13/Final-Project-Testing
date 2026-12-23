| Command                     | Target                                                                  | Value                  |
| :-------------------------- | :---------------------------------------------------------------------- | :--------------------- |
| open                        | http://readsphere.com:8000/logout                                       |                        |
| open                        | http://readsphere.com:8000/login                                        |                        |
| type                        | id=email                                                                | info@pelitalibrary.com |
| type                        | id=password                                                             | READ_56054406_SPHERE   |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                             |                        |
| verifyElementPresent        | xpath=//p[normalize-space()='TOTAL STUDENTS']                           |                        |
| open                        | http://pelita.readsphere.com:8000/admin/return                          |                        |
| storeXpathCount             | //tr[th and count(td)=7]                                                | activeBefore           |
| open                        | http://pelita.readsphere.com:8000/admin/borrow                          |                        |
| storeAttribute              | xpath=(//button[normalize-space()='Select Books'])[1]@data-modal-target | modalId                |
| click                       | xpath=(//button[normalize-space()='Select Books'])[1]                   |                        |
| pause                       | 1000                                                                    |                        |
| clickAndWait                | xpath=//div[@id='${modalId}']//button[normalize-space()='Confirm']      |                        |
| verifyTextPresent           | Please select at least one book.                                        |                        |
| captureEntirePageScreenshot | S4-B4-borrow.png                                                        |                        |
| open                        | http://pelita.readsphere.com:8000/admin/return                          |                        |
| verifyXpathCount            | //tr[th and count(td)=7]                                                | ${activeBefore}        |
| captureEntirePageScreenshot | S4-B4-return.png                                                        |                        |
