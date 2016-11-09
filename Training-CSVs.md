There are several training CSVs that are be produced by the ML Training Preprocessor. They are available on redis to the `training-algorithm`.

`learning:survey_training.csv`

|               | Question_1       |  Question_2...  |
| ------------- |:----------------:|:---------------:|
| User_1        |       1          |       0         |
| User_2        |       2          |        1        |
| User_3        |       3          |        0        |


`learning:survey_features.csv`

|               | Type             |  # of Categories  |
| ------------- |:----------------:|:-----------------:|
| Question_1    |     categorical  |       2           |
| Question_2    |       numerical  |                   |
| Question_3    |  categorical     |        5          |

`learning:college_training.csv`

|               | Feature_1        |  Feature_1...   |
| ------------- |:----------------:|:---------------:|
| College_1     |       1          |       0         |
| College_2     |       2          |        1        |
| College_3     |       3          |        0        |


`learning:college_features.csv`

|               | Type             |  # of Categories  |
| ------------- |:----------------:|:-----------------:|
| Feature_1     |     categorical  |       2           |
| Feature_2     |       numerical  |                   |
| Feature_3     |  categorical     |        5          |
