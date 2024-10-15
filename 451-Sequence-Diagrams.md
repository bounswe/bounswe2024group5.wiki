## 1. Create Quiz

## 2. Solve Quiz

## 3. Edit Quiz

## 4. Create a Forum Post 
```mermaid
sequenceDiagram
    actor R as Registered User
        R->>+ Post: add(post)
        Post->>+ Database: create_post(registered_user, post_title, content, tag)
        alt insertion is successful
            Database-->>Post: success: "add post to forum"
            Post-->>R: success: "post is added."
        else 
            Database-->>-Post: failure: "try again adding the post to the forum"
            Post-->>-R: failure
        end
```

## 5. Comment to a Forum Post 

## 6. Search in Forum 

## 7. Login 

## 8. Register


# Authors

Deniz, Ebrar, Fahreddin, Utku