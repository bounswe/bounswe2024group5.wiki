## 1. Create Quiz
```mermaid
sequenceDiagram
    actor R as Registered User
        R->>+ Quiz: createQuiz(quiz)
        Quiz->>+ Database: create_quiz(registered_user, quiz)
        alt insertion is successful
            Database-->>Quiz: success
            Quiz-->>R: success
        else 
            Database-->>-Quiz: failure
            Quiz-->>-R: failure
        end
```

## 2. Solve Quiz
```mermaid
sequenceDiagram
    actor U as User
    participant LP as ListingPage
    participant QP as QuizPage
    participant BE as Backend
    participant DB as Database

    U->>+LP: Select Quiz
    LP->>+BE: Get Quiz Details(quizId)
    BE->>+DB: Fetch Quiz
    DB-->>-BE: Quiz Data
    BE-->>-LP: Quiz Details
    LP->>+QP: Navigate to Quiz(quizDetails)

    loop For each question
        QP->>U: Display Question
        U->>QP: Select Answer
        QP->>QP: Evaluate Answer
        QP->>U: Show Result
        U->>QP: Next Question
    end

    QP->>U: Display Final Score
    QP->>+BE: Submit Quiz Results(score, answers)
    BE->>+DB: Save Quiz Results
    DB-->>-BE: Confirmation
    BE-->>-QP: Submission Confirmed
    QP->>U: Show Quiz Completion
```

## 3. Edit Quiz
```mermaid
sequenceDiagram
    actor R as Registered User
        R->>+ Quiz: editQuiz(quiz)
        Quiz->>+ Database: edit_quiz(registered_user, quiz)
        alt insertion is successful
            Database-->>Quiz: success
            Quiz-->>R: success
        else 
            Database-->>-Quiz: failure
            Quiz-->>-R: failure
        end
```

## 4. Create a Forum Post 
```mermaid
sequenceDiagram
    actor R as Registered User
        R->>+ Post: add(post)
        Post->>+ Database: create_post(registered_user, post_title, content, tag)
        alt insertion is successful
            Database-->>Post: <Post added to forum>
            Post-->>R: success: "post is added."
        else 
            Database-->>-Post: <ERR_CODE>
            Post-->>-R: displayError(ERR_CODE, 'Try again adding the post to the forum')
        end
```

## 5. Comment to a Forum Post 
```mermaid
sequenceDiagram
    actor R as User
    R->>+ForumPage: click:choose a Post
    ForumPage->>+Post: viewPost
    Post->>+R: displayPost
    create participant CreateAComment
    R->> CreateAComment: write a Comment
    destroy CreateAComment
    CreateAComment-->> R: switch:PostPage
    R->>+Post: commentToAPost(post_id, comment)
    Post->>+ Database: addComment(content: Content, commenter: UserId)
    alt Success
        Database-->>Post: <Comment added to Post>
        Post-->>R: Comment is added.
    else Failure
        Database-->>-Post: <ERR_CODE>
        Post-->>-R: displayError(ERR_CODE, 'Comment could not be added')
    end
```

## 6. Search in Forum 

```mermaid
sequenceDiagram
    actor U as User
    participant FP as ForumPage
    participant S as SearchEngine
    participant DB as Database
    participant LDS as LinkedDataSource

    U->>+FP: enterSearchQuery(query)
    FP->>+S: performSearch(query)
    S->>+DB: searchPosts(query)
    DB-->>-S: relatedPosts
    S->>+LDS: getLexvoData(query)
    LDS-->>-S: lexvoData
    S-->>-FP: searchResults(relatedPosts, lexvoData)
    FP-->>-U: displaySearchResults()

    U->>+FP: selectPost(postId)
    FP->>+DB: getPostDetails(postId)
    DB-->>-FP: postDetails
    FP-->>-U: displayPostDetails()
```

## 7. Login 

## 8. Register


# Authors

[Deniz](https://github.com/bounswe/bounswe2024group5/wiki/Özgür-Deniz-Demir), [Ebrar](https://github.com/bounswe/bounswe2024group5/wiki/Asude-Ebrar-K%C4%B1z%C4%B1lo%C4%9Flu), [Fahreddin Özcan](https://github.com/bounswe/bounswe2024group5/wiki/Fahreddin-%C3%96zcan), Utku