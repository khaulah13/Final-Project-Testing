| Command                     | Target                                                                               | Value                  |
| :-------------------------- | :----------------------------------------------------------------------------------- | :--------------------- |
| open                        | http://readsphere.com:8000/logout                                                    |                        |
| open                        | http://readsphere.com:8000/login                                                     |                        |
| type                        | id=email                                                                             | info@pelitalibrary.com |
| type                        | id=password                                                                          | READ_56054406_SPHERE   |
| clickAndWait                | xpath=//button[normalize-space()='Sign in']                                          |                        |
| verifyElementPresent        | xpath=//p[normalize-space()='TOTAL STUDENTS']                                        |                        |
| open                        | http://pelita.readsphere.com:8000/admin/student                                      |                        |
| verifyElementPresent        | xpath=//tr[th[normalize-space()='20250001']]                                         |                        |
| click                       | xpath=//button[@data-modal-target='add-modal']                                       |                        |
| pause                       | 1000                                                                                 |                        |
| type                        | xpath=//div[@id='add-modal']//input[@name='student_id']                              | 20250002               |
| type                        | xpath=//div[@id='add-modal']//input[@name='name']                                    | Siti Aminah            |
| type                        | xpath=//div[@id='add-modal']//input[@name='email']                                   | siti@kampus.ac.id      |
| type                        | xpath=//div[@id='add-modal']//input[@name='course']                                  | Informatika            |
| type                        | xpath=//div[@id='add-modal']//input[@name='college']                                 | STMIK Uji              |
| select                      | xpath=//div[@id='add-modal']//select[@name='school_year']                            | label=2                |
| clickAndWait                | xpath=//div[@id='add-modal']//button[@type='submit']                                 |                        |
| verifyTextPresent           | Student added successfully.                                                          |                        |
| verifyElementPresent        | xpath=//tr[th[normalize-space()='20250002'] and td[normalize-space()='Siti Aminah']] |                        |
| click                       | xpath=//button[@data-modal-target='add-modal']                                       |                        |
| pause                       | 1000                                                                                 |                        |
| type                        | xpath=//div[@id='add-modal']//input[@name='student_id']                              | 20250001               |
| type                        | xpath=//div[@id='add-modal']//input[@name='name']                                    | Dewi Lestari           |
| type                        | xpath=//div[@id='add-modal']//input[@name='email']                                   | dewi@kampus.ac.id      |
| type                        | xpath=//div[@id='add-modal']//input[@name='course']                                  | Informatika            |
| type                        | xpath=//div[@id='add-modal']//input[@name='college']                                 | STMIK Uji              |
| select                      | xpath=//div[@id='add-modal']//select[@name='school_year']                            | label=2                |
| clickAndWait                | xpath=//div[@id='add-modal']//button[@type='submit']                                 |                        |
| verifyTextPresent           | This student ID already exists.                                                      |                        |
| verifyElementNotPresent     | xpath=//td[normalize-space()='dewi@kampus.ac.id']                                    |                        |
| captureEntirePageScreenshot | S3-B2-students.png                                                                   |                        |
