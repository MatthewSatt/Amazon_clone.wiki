![Screen Shot 2022-02-14 at 3 51 00 PM](https://user-images.githubusercontent.com/85750283/153966353-db329c66-c587-428c-bcb9-099660edfa4f.png)

## Users

---

|   Column Name  | Data Type |      Constraints |
| :------------- | :-------: | ---------------: |
| id             |  integer  |     PK, Not null |
| firstName      |  varchar  |         Not null |
| lastName       |  varchar  |         Not null |
| username       |  varchar  |         Not null |
| email          |  varchar  | unique, Not null |
| hashedPassword |  varchar  |         Not null |


## MoodList

---

|   Column Name  | Data Type |      Constraints |
| :------------- | :-------: | ---------------: |
| id             |  integer  |     PK, Not null |
| name           |  varchar  |         Not null |
| colorTheme     |  varchar  |         Not null |
| userId         |  int      |     FK, Not null |



## Songs

---

|   Column Name  | Data Type |      Constraints |
| :------------- | :-------: | ---------------: |
| id             |  integer  |     PK, Not null |
| name           |  varchar  |         Not null |
| artist         |  varchar  |         Not null |
| rating         |  integer  |         Not null |
| userId         |  integer  |     FK, Not null |
| moodListId     |  integer  |     FK, Not null |


