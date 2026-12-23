| Command      | Target                                                               | Value            |
| :----------- | :------------------------------------------------------------------- | :--------------- |
| open         | http://readsphere.com:8000/logout                                    |                  |
| open         | http://readsphere.com:8000/login                                     |                  |
| type         | id=email                                                             | admin@gmail.com  |
| type         | id=password                                                          | admin12345       |
| clickAndWait | xpath=//button[normalize-space()='Sign in']                          |                  |
| open         | http://readsphere.com:8000/landlord/dashboard                        |                  |
| verifyText   | xpath=//p[normalize-space()='TOTAL TENANTS']/following-sibling::p[1] | regexp:^\s*5\s*$ |
| verifyText   | xpath=//p[normalize-space()='FREE TENANTS']/following-sibling::p[1]  | regexp:^\s*3\s*$ |
| verifyText   | xpath=//p[normalize-space()='PRO TENANTS']/following-sibling::p[1]   | regexp:^\s*2\s*$ |
| click        | xpath=//button[normalize-space()='Generate Reports']                 |                  |
| pause        | 3000                                                                 |                  |
