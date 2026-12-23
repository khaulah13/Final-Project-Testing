| Command                     | Target                                                                                                      | Value                  |
| :-------------------------- | :---------------------------------------------------------------------------------------------------------- | :--------------------- |
| open                        | http://readsphere.com:8000/logout                                                                           |                        |
| open                        | http://readsphere.com:8000/login                                                                            |                        |
| type                        | id=email                                                                                                    | info@pelitalibrary.com |
| type                        | id=password                                                                                                 | READ_56054406_SPHERE   |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                                                                 |                        |
| verifyElementPresent        | xpath=//p[normalize-space()='TOTAL STUDENTS']                                                               |                        |
| open                        | http://pelita.readsphere.com:8000/admin/book                                                                |                        |
| verifyElementPresent        | xpath=//tr[td[1][normalize-space()='Buku Hapus Uji']]                                                       |                        |
| storeXpathCount             | //tbody/tr[td]                                                                                              | bookBefore             |
| storeEval                   | ${bookBefore} - 1                                                                                           | bookExpected           |
| storeAttribute              | xpath=//tr[td[1][normalize-space()='Buku Hapus Uji']]//button[normalize-space()='Remove']@data-modal-target | modalId                |
| click                       | xpath=//tr[td[1][normalize-space()='Buku Hapus Uji']]//button[normalize-space()='Remove']                   |                        |
| pause                       | 1000                                                                                                        |                        |
| verifyTextPresent           | Are you sure you want to remove Buku Hapus Uji?                                                             |                        |
| clickAndWait                | xpath=//div[@id='${modalId}']//button[@type='submit']                                                       |                        |
| verifyTextPresent           | Book deleted successfully.                                                                                  |                        |
| verifyElementNotPresent     | xpath=//tr[td[1][normalize-space()='Buku Hapus Uji']]                                                       |                        |
| verifyXpathCount            | //tbody/tr[td]                                                                                              | ${bookExpected}        |
| captureEntirePageScreenshot | S3-B4-books.png                                                                                             |                        |
| open                        | http://pelita.readsphere.com:8000/admin/student                                                             |                        |
| verifyElementPresent        | xpath=//tr[th[normalize-space()='20250099']]                                                                |                        |
| storeXpathCount             | //tbody/tr[th]                                                                                              | studentBefore          |
| storeEval                   | ${studentBefore} - 1                                                                                        | studentExpected        |
| click                       | xpath=//tr[th[normalize-space()='20250099']]//button[normalize-space()='Remove']                            |                        |
| pause                       | 1000                                                                                                        |                        |
| clickAndWait                | xpath=//div[@id='remove-modal-20250099']//button[@type='submit']                                            |                        |
| verifyTextPresent           | Student deleted successfully.                                                                               |                        |
| verifyElementNotPresent     | xpath=//tr[th[normalize-space()='20250099']]                                                                |                        |
| verifyXpathCount            | //tbody/tr[th]                                                                                              | ${studentExpected}     |
| captureEntirePageScreenshot | S3-B4-students.png                                                                                          |                        |
