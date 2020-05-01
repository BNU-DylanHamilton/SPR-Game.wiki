# Tasks 2.1 - 2.8 ~ SPR Game

## Program Implementation
![image](https://user-images.githubusercontent.com/60743070/80783253-0c2c0c00-8b71-11ea-93af-060b0df5c1d7.png)
![image](https://user-images.githubusercontent.com/60743070/80783269-1948fb00-8b71-11ea-9b9e-c8e70c82e03d.png)
![image](https://user-images.githubusercontent.com/60743070/80783291-31b91580-8b71-11ea-81bd-dc9372d5d305.png)
![image](https://user-images.githubusercontent.com/60743070/80783308-45fd1280-8b71-11ea-9e50-7be160f627e3.png)
![image](https://user-images.githubusercontent.com/60743070/80783362-67f69500-8b71-11ea-97c2-6d6fb5e079b9.png)

## Software Testing
| Test           | Data                        | Expected                                                                                           | Actual                                                              | Comment           |
|----------------|-----------------------------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|-------------------|
| Outcome - lose | User - Scissors comp - Rock | The user should lose this round and the comp score should have 2 added to it                       | The user lost and 2 points were added to  the computer score        | Works as expected |
| Outcome - Win  | User - Rock Comp - Scissors | The user should win this round and the user score should  have 2 added to it                       | The user won and 2 points were added to  the user score             | Works as expected |
| Outcome - Draw | Both - Paper                | Neither person should win, but both scores should add 1                                            | The outcome was a draw and both parties  received 1 point           | Works as expected |
| Selection      | Paper                       | When paper is selected it should set the user choice as  paper and set the image as paper          | The image is set as paper and paper is set as the user choice       | Works as expected |
| Selection      | Rock                        | When rock is selected it should set the user choice as  rock and set the image as rock             | The image is set as rock and rock is set as the user choice         | Works as expected |
| Selection      | Scissors                    | When scissors is selected it should set the user choice  as scissors and set the image as scissors | The image is set as scissors and scissors is set as the user choice | Works as expected |