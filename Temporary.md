### HTML Structures

```HTML
<button class="button-modal-js" data-modal-js="unique-modal-id-name" type="button">Open unique modal id</button>
```
* `data-modal-js` attribute must be the same as in the modal.

```HTML
<div class="modal-js" data-modal-js="unique-modal-id-name">
	<div class="container">
		<div class="content">
			<h2>Title of the modal</h2>
			<p>Content of the modal</p>
		</div>
		<button class="close-button" type="button">
			<svg viewBox="0 0 24 24">
				<polygon points="12,13.9 22.1,23.9 24,22 13.9,12 23.9,1.9 22,0 12,10.1 1.9,0.1 0,2 10.1,12 0.1,22.1 2,24"/>
			</svg>
			Close
		</button>
	</div>
</div>
```
* `data-modal-js` attribute must be the same as in the button.
* `<div class="content"></div>` can have any content inside. This demo contains an `h2` and `p`, but it's only a demo.

---

### CSS Variables

##### `--modal-js--background`
* Sets the background color of the modal.
* The default value is: `rgba(0, 0, 0, 0.6)`

##### `--animation_close--time`
* Sets the duration of the closing animation.
* The default value is: `0.4s`

##### `--animation_open--time`
* Sets the duration of the opening animation.
* The default value is: `0.4s`

##### `--modal-js--container--background`
* Sets the background color of the container.
* The default value is: `white`

##### `--modal-js--container--color`
* Sets the color of the text and heading inside the container.
* The default value is: `black`
* If the tag has its own color setted, it won't inherit the color of the content container.

##### `--modal-js--container--max-width`
* Sets the maximum width of the container.
* The default value is: `782px`

##### `--modal-js--content--padding`
* Sets the padding of the content container, so that the content is not over the edges.
* The default value is: `20px 24px` (20px for top and bottom, 24px for right and left)