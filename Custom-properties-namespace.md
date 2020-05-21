### Index
* [Defining a namespace](##defining-a-namespace)
* [CSS examples](#css-examples)
* [Avoiding the specificity tree](#avoiding-the-specificity-tree)
* [Advanced @keyframes example](#advanced-keyframes-example)

---

### Defining a namespace
* Global variables don't have a prefix.
* Ids are prefixed with `i`.
* Classes don't have a prefix.
* Tags are prefixed with `t`.
* Hypens are kept.
* Spaces are replaced by two hypens.
* Attributes, pseudo-classes and pseudo-elements are separated by underscores and don't have a prefix. It shouldn't collision with class names if you name them accordingly.
* Classes or ids that belongs to the same tag are separated by underscores.
* Properties goes at the end, separated by two hypens and abbreviated like Emmet abbreviations.
* `@keyframes` have the prefix `kf`.
* Custom properties don't need to follow the specificity tree to be unique.

---

### CSS examples
```CSS
.form-control {
	background: var(--form-control--bg, black);
}

.category .item img[alt] {
	height: var(--category--item--t-img_alt--h, 9.6rem);
}

#about h2 .detail::before {
	overflow: var(--i-about--t-h2--detail_before--ov);
}

h2#with-image.heading [data-tabs="8"] {
	height: var(--t-h2_i-with-image_heading--data-tabs-8--h);
}

.text:hover::before {
	content: var(--text_hover_before--cnt, "Empty");
}
```

---

### Avoiding the specificity tree
```SCSS
.tooltip{
	&:hover {
		--tooltip--op: 1;
	}
	&::before {
		opacity: var(--tooltip--op, 0);
		// `--tooltip_before--op` should have been the name, but it's not
		// necessary since it won't collide with any other var from this class.
	}
}


```

---

### Advanced @keyframes example
```SCSS
@keyframes fade-in-or-out {
	to {
		opacity: var(--kf--fade-in-or-out);
	}
}

.section {
	--kf--fade-in-or-out: 1;
	opacity: 0;
	&.fade-in {
		animation: 1.2s linear forwards fade-in-or-out;
	}
}
```