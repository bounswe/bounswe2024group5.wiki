# JSON-LD Standard

JSON-LD is a **lightweight Linked Data format** that builds on JSON. It's designed to help create a network of interconnected data that both humans and machines can read. It adds context to regular JSON by defining how the data should be interpreted as linked data.

## Key Benefits:

* Easy to read and write (builds on familiar JSON)
* Seamless integration with existing JSON-based APIs
* Provides semantic meaning to data
* Enables data linking across different systems
* SEO benefits (Google uses JSON-LD for rich snippets)

## Requirements:

Must include @context to define terms
Resources should have @id fields for unique identification
Should use @type to define the type of resource
Must use consistent vocabulary/schema
Should support expansion and compaction

## How to enforce

* Provide consistent @context definitions
* Us proper @id and @type annotations
* Maintain linked data relationships
* Support validation and normalization
* Enable SEO-friendly data structure

# ARIA

ARIA, or Accessible Rich Internet Applications, is a set of attributes that add accessibility information to web content and applications. It is designed to enhance the usability of web applications for individuals with disabilities by providing extra context that screen readers and other assistive technologies can use to interpret web elements. 

## Key Benefits:

* Improves Accessibility: Provides labels, roles, and properties for elements that standard HTML may not natively support, making interactive components accessible to all users.
* Enhances Navigation: Allows users with disabilities to navigate complex components (like menus, sliders, and dialogs) more effectively.
* Increases Inclusivity: Ensures content is usable by a larger audience, promoting inclusivity and adhering to accessibility best practices.
* Supports Compliance: Assists in meeting legal and industry requirements, such as WCAG (Web Content Accessibility Guidelines) and ADA (Americans with Disabilities Act).


## Requirements:


## How to enforce

# Resources:
* https://www.w3.org/TR/json-ld11/
