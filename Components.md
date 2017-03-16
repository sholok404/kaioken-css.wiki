## Navbar

The navbar is very simple. It basically removes any styling from lists and links.

### Vertical navbar:
```
<ul class="nav">
    <li class="nav-item"><a href="#">Link</a></li>
    <li class="nav-item"><a href="#">Link</a></li>
    <li class="nav-item"><a href="#">Link</a></li>
    <li class="nav-item"><a href="#">Link</a></li>
</ul>
```
### Horizontal navbar:
```
<ul class="nav grid">
    <li class="nav-item col-1"><a href="#">Link</a></li>
    <li class="nav-item col-1"><a href="#">Link</a></li>
    <li class="nav-item col-1"><a href="#">Link</a></li>
    <li class="nav-item col-1"><a href="#">Link</a></li>
</ul>
```

### Horizontal fixed navbar:
```
<ul class="nav nav-fixed grid">
    <li class="nav-item col-1"><a href="#">Link</a></li>
    <li class="nav-item col-1"><a href="#">Link</a></li>
    <li class="nav-item col-1"><a href="#">Link</a></li>
    <li class="nav-item col-1"><a href="#">Link</a></li>
</ul>
```

## Footer

The footer is basically a 100% width container with 7% padding. Not really much.
You can also use the `footer-fixed`
class to create a fixed footer.

## Media
### Classes:
* Responsive images: `img`
* Responsive videos: `video`

## Helper tags
The ```hidden``` class makes an element completely invisible. The `invisible`
class makes an element visually invisible. `clearfix` does what it says (if you don't know what that is, Google it up).
