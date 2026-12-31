<h1 align="center">Bilibili-inspired Video Community v1.0</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

An original practice project built with **Spring Boot + Vue 3**, aiming to recreate the Bilibili user experience in a video community system. It includes **user-facing** and **administration** interfaces, covering search, danmaku, comments, direct messages, social posts, moderation, and analytics.

> This project represents a milestone in hands-on learning. Complete source code, API documentation, and SQL scripts are available in the repository.

<p align="center"><img src="./bili.png"></p>

* * *

## Project Overview

The project covers the core workflows of a video content community:

* User registration, sign-in, and profile management
* Video browsing, playback, interaction, and recommendations
* Search, viewing history, favorites, submissions, social posts, and direct messages
* Administrative moderation, user and post management, logs, and trend analysis
* Scheduled cleanup of older data

* * *

## Technology Stack

### Frontend

* Vue 3
* Vite
* Element Plus
* ECharts
* Axios
* VeeValidate + Yup
* GSAP
* Lodash
* VueUse
* vue3-video-play
* vue3-danmaku
* CryptoJS
* crypted-vue-route

### Backend

* Spring Boot
* MySQL
* MyBatis
* Druid
* Redis
* Elasticsearch
* High Level REST Client
* RabbitMQ
* Spring AMQP
* Spring Security
* JWT
* Sensitive-Word
* Hutool
* Lombok
* Fastjson / Jackson
* Alibaba Cloud OSS
* WebSocket
* RESTful API

* * *

## Feature Overview

### User Interface

#### 1. Registration / Sign-in

* Real-time form validation
* User password encryption
* Extensible to email verification

#### 2. Home

* Recommended videos
* Real-time top 10 trending searches
* Display and clear search history

#### 3. Video Playback

* Display title, creator, description, tags, date, and other details
* Send and receive danmaku in real time
* Follow, unfollow, or prioritize creators
* Nested comments, mentions, image comments, and pagination
* Likes, coin tipping, favorites, and sharing
* Automatically play the next recommended video

#### 4. Search

* Encrypted search-term transmission and storage
* Keyword highlighting
* Multi-criteria video filtering
* User search and follower-count filtering
* Paginated search results

#### 5. Personal Profile

* Edit avatar, nickname, and biography
* Change password
* View submissions, favorites, and videos tipped with coins
* Manage submission collections
* Manage favorite folders
* Manage social posts

#### 6. Social Feed

* Publish text, images, image galleries, videos, and tagged posts
* Feed of followed users
* Aggregate posts from an individual user
* Sensitive-word filtering
* Share videos as social posts
* Like and comment on posts

#### 7. Direct Messages

* Real-time messaging between mutual followers
* New-video notifications
* Read/unread messages
* Delete and recall messages
* Multimedia messages
* Interaction and system notifications
* Subscription notifications

#### 8. Viewing History

* Record videos viewed each day by date
* Enable or disable viewing history
* Clear history with one click

#### 9. Submissions

* Upload and submit videos
* Edit titles, descriptions, and tags
* Sensitive-word filtering
* Manage submission status
* Data overview
* Follower, like, and favorite trends
* Manage and search comments

* * *

### Administration

#### 1. Sign-in

* Form validation

#### 2. Dashboard

* Display administrator information
* Video moderation status statistics
* Platform data overview

#### 3. Data Trends

* Submission trends
* Registration trends
* Switch between 7-, 30-, and 90-day views

#### 4. Video Moderation

* Separate pending, rejected, and approved videos
* Filter and paginate results
* View video details
* Approve, reject, or remove videos

#### 5. Social Post Management

* Paginated social posts
* Remove policy-violating posts
* Filter by date range

#### 6. User Management

* Paginated user information
* Filter by registration time and status
* Search users
* Disable accounts and notify users

#### 7. Administrator List

* Paginated administrator information
* Search and filter
* Freeze violating accounts

#### 8. Logs

* Paginated user-side and administration logs
* Filter by date range

* * *

## Automatic Cleanup of Older Data

The project uses Spring Task to clean up the following data every day at 2:00 AM:

* Chat records older than six months
* Each user's viewing history older than 15 days
* Search data with fewer than 100 searches in a day
* Logs older than six months

* * *

## Project Highlights

* Decoupled frontend and backend
* Broad feature coverage close to that of a real community product
* Real-time communication, moderation workflows, analytics, and search optimization
* Core community features such as danmaku, comments, following, direct messages, and social feeds
* Suitable for Java full-stack practice or as a portfolio project

* * *

## Notes

* A milestone-based learning project
* Several rounds of database schema and API iterations
* Both frontend and backend have room for further improvements
* Currently implemented as a monolith, with potential for clearer modularization

* * *

## Source Code and Documentation

* Frontend and backend source code
* API documentation
* SQL scripts

See the corresponding GitHub repository for the complete material.

* * *
