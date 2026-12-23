| Command              | Target                                                | Value                  |
| :------------------- | :---------------------------------------------------- | :--------------------- |
| open                 | http://readsphere.com:8000/logout                     |                        |
| open                 | http://readsphere.com:8000/login                      |                        |
| type                 | id=email                                              | info@pelitalibrary.com |
| type                 | id=password                                           | READ_56054406_SPHERE   |
| clickAndWait         | xpath=//button[normalize-space()='Sign in']           |                        |
| verifyElementPresent | xpath=//p[normalize-space()='TOTAL STUDENTS']         |                        |
| open                 | http://pelita.readsphere.com:8000/admin/book          |                        |
| click                | xpath=//button[@data-modal-target='add-modal']        |                        |
| pause                | 1000                                                  |                        |
| type                 | xpath=//div[@id='add-modal']//input[@name='title']    | Laskar Pelangi         |
| type                 | xpath=//div[@id='add-modal']//input[@name='author']   | Andrea Hirata          |
| type                 | xpath=//div[@id='add-modal']//input[@name='quantity'] | 3                      |
| clickAndWait         | xpath=//div[@id='add-modal']//button[@type='submit']  |                        |
| verifyTextPresent    | Book added successfully.                              |                        |
