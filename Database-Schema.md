# Mystify Database Schema

# Users
| Column Name     |  Data Type    | Details                   |
| :-----------:   |:-------------:| :----:                    |
|      id         |    Integer    | not null, primary key     |
|     email       |    String     | not null, unique, index   |
| password_digest |    String     | not null, unique to email |
| session_token   |    String     | not null, unique          |
|   created_at    |    String     | not null                  |
|   updated_at    |    String     | not null                  |



# Notes
| Column Name     |  Data Type    | Details                                 |
| :-----------:   |:-------------:| :----:                                  |
|      id         |    Integer    | not null, primary key                   |
|     title       |    String     | not null, unique on notebook_id, index  |
|    content      |    String     | not null                                |
|  content_plain  |    String     | not null                                |
|    flag_id      |    Integer    | not null, foreign key                   |
|    user_id      |    Integer    | not null, foreign key, index            |
|  notebook_id    |    Integer    | not null, foreign key, index            |
|   created_at    |    DateTime   | not null                                |
|   updated_at    |    DateTime   | not null                                |


# Artists
| Column Name     |  Data Type    | Details                                 |
| :-----------:   |:-------------:| :----:                                  |
|      id         |    Integer    | not null, primary key                   |
|     title       |    String     | not null, unique on notebook_id, index  |
|    content      |    String     | not null                                |

# Albums
| Column Name     |  Data Type    | Details                                 |
| :-----------:   |:-------------:| :----:                                  |
|      id         |    Integer    | not null, primary key                   |
|     title       |    String     | not null, unique on notebook_id, index  |
|    content      |    String     | not null                                |

# Tracks
| Column Name     |  Data Type    | Details                                 |
| :-----------:   |:-------------:| :----:                                  |
|      id         |    Integer    | not null, primary key                   |
|     title       |    String     | not null, unique on notebook_id, index  |
|    content      |    String     | not null                                |

# Playlists
| Column Name     |  Data Type    | Details                                 |
| :-----------:   |:-------------:| :----:                                  |
|      id         |    Integer    | not null, primary key                   |
|     title       |    String     | not null, unique on notebook_id, index  |
|    content      |    String     | not null                                |


# Playlists-Tracks
| Column Name     |  Data Type    | Details                                 |
| :-----------:   |:-------------:| :----:                                  |
|      id         |    Integer    | not null, primary key                   |
|     title       |    String     | not null, unique on notebook_id, index  |
|    content      |    String     | not null                                |