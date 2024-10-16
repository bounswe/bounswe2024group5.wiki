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