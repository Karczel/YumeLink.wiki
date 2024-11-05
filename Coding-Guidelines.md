# YumeLink Coding Guidelines
## Coding Style
Follow flake8 coding style with 
  * `flake8`
  * `flake8-docstring`
### Example:
```py
def calculate_area(radius):
    """Calculate the area of a circle given its radius.
    
    Args:
        radius (float): The radius of the circle.
    
    Returns:
        float: The area of the circle.
    """
    if radius < 0:
        raise ValueError("Radius cannot be negative")
    return 3.14159 * radius ** 2
```

* coding conventions
* DRY - Don't repeat yourself
* Don't reinvent the wheel
* Query optimization
* Error Handling
* Sensitive data settings
* Testing
* Resolve conflicts with group review and merge.
* issue format
* merge request format