| Command                     | Target                                                                                                      | Value                  |
| :-------------------------- | :---------------------------------------------------------------------------------------------------------- | :--------------------- |
| open                        | http://readsphere.com:8000/logout                                                                           |                        |
| open                        | http://readsphere.com:8000/login                                                                            |                        |
| type                        | id=email                                                                                                    | info@pelitalibrary.com |
| type                        | id=password                                                                                                 | READ_56054406_SPHERE   |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                                                                 |                        |
| verifyElementPresent        | xpath=//p[normalize-space()='TOTAL STUDENTS']                                                               |                        |
| open                        | http://pelita.readsphere.com:8000/admin/borrow                                                              |                        |
| verifyText                  | xpath=//tr[td[1][normalize-space()='Laskar Pelangi (Revisi)']]/td[4]                                        | regexp:^\s*5\s*$       |
| storeAttribute              | xpath=//tr[th[normalize-space()='20250002']]//button[normalize-space()='Select Books']@data-modal-target    | modalId                |
| click                       | xpath=//tr[th[normalize-space()='20250002']]//button[normalize-space()='Select Books']                      |                        |
| pause                       | 1000                                                                                                        |                        |
| click                       | xpath=//div[@id='${modalId}']//tr[th[normalize-space()='Laskar Pelangi (Revisi)']]//input[@type='checkbox'] |                        |
| clickAndWait                | xpath=//div[@id='${modalId}']//button[normalize-space()='Confirm']                                          |                        |
| verifyTextPresent           | Books successfully borrowed by the student.                                                                 |                        |
| open                        | http://pelita.readsphere.com:8000/admin/borrow                                                              |                        |
| verifyText                  | xpath=//tr[td[1][normalize-space()='Laskar Pelangi (Revisi)']]/td[4]                                        | regexp:^\s*4\s*$       |
| verifyElementPresent        | xpath=//tr[td[2][normalize-space()='Siti Aminah'] and td[3][normalize-space()='Laskar Pelangi (Revisi)']]   |                        |
| captureEntirePageScreenshot | S4-B1-borrow.png                                                                                            |                        |
| open                        | http://pelita.readsphere.com:8000/admin/return                                                              |                        |
| verifyElementPresent        | xpath=//tr[td[1][normalize-space()='Siti Aminah'] and td[4][normalize-space()='Laskar Pelangi (Revisi)']]   |                        |
| captureEntirePageScreenshot | S4-B1-return.png                                                                                            |                        |
