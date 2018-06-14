# Tubia walkthrough video's
This is the implementation guide of the Tubia video player project. An HTML5 player used for displaying gaming walkthrough video's matching its context.

Tubia.com offers walkthrough video’s to gaming publishers, for free. Many gamers seek out helpful tutorials and videos to help them when they get stuck in a game. We facilitate this and create helpful content that helps gamers beat their favorite web games! By embedding our video walkthroughs on your website, you can not only help your users beat a difficult part of a game, but also increase your revenue and user engagement.

Running into any issues? <a href="support@tubia.com" target="_blank">support@tubia.com</a>

## Implementation within a page
The player should be implemented within a page by loading it through our CDN. Specific information of the player features and usages can be found at the <a href="https://github.com/GameDistribution/tubia-walkthrough-videos/wiki" target="_blank">wiki</a>.

### Example
#### Embed as web component
Add the following script to your document.
```
window["TUBIA_OPTIONS"] = {
    "container": '[YOUR CONTAINER ELEMENT ID HERE]',
    "publisherId": '[YOUR PUBLISHER ID HERE]',
    "gameId": '[YOUR GAME ITS IDENTIFIER]',
    "title": '[YOUR GAME ITS TITLE]',
    "gdprTracking": true,
    "gdprTargeting": true,
};
(function (d, s, id) {
    var js, fjs = d.getElementsByTagName(s)[0];
    if (d.getElementById(id)) return;
    js = d.createElement(s);
    js.id = id;
    js.src = 'https://player.tubia.com/libs/gd/gd.js';
    fjs.parentNode.insertBefore(js, fjs);
}(document, 'script', 'tubia-playerjs'));
```

You can also initialise the Tubia instance by simply (re)creating it. This is useful for when you want to load Tubia within a web application. Just make sure you pass the options as arguments in the constructor, instead of binding them to the window element. Otherwise the instance would auto initialise.
```
new Tubia.Player.default({
    "container": '[YOUR CONTAINER ELEMENT ID HERE]',
    "publisherId": '[YOUR PUBLISHER ID HERE]',
    "gameId": '[YOUR GAME ITS IDENTIFIER]',
    "title": '[YOUR GAME ITS TITLE]',
    "gdprTracking": [SET BY YOUR GDPR SOLUTION],
    "gdprTargeting": [SET BY YOUR GDPR SOLUTION],
});
```

#### Embed as <iframe>
It is also possible to embed the Tubia video player within a simple <iframe> element. However, you won't be able to hook into the callbacks.
```
<iframe 
    scrolling="no" 
    frameborder="0" 
    allowfullscreen="allowfullscreen" 
    style="margin: 0px; padding: 0px;" width="640" height="480" 
    src="https://player.tubia.com/?pubid=[YOUR PUBLISHER ID HERE]&url=[URL ENCODED CURRENT PAGE URL]&title=[YOUR GAME ITS TITLE, ENCODED]&gameid=[YOUR GAME ITS IDENTIFIER]&lang=[GEO CODE]">
</iframe>
```
You can use all of the properties described below as query variables within the iframe source url.

## Callbacks & Properties
### Properties
You can use the following properties:

| Property | Mandatory | Default | Description |
| --- | --- | --- | --- |
| container | No | {String} 'player' | The container element id value. The HTML5 player will be embedded within. |
| publisherId | Yes | {String} '' | Your Tubia publisher identifier. |
| gameId | Yes | {String} '' | A unique identifier of your page content. We use this data to match a video with your identifier. |
| title | Yes | {String} '' | The name of your game. This values is used within the video player, but we also use this data to match a video with your title. |
| colorMain | No | {String} '' | The main theme color of the HTML5 video player. |
| colorAccent | No | {String} '' | The accent theme color of the HTML5 video player. |
| gdprTracking | Yes | {Boolean} null | Enable client tracking solutions. |
| gdprTargeting | Yes | {Boolean} null | Enable client advertisement targeting solutions. |
| debug | No | {Boolean} false | Enable debugging. Please keep it to false when publishing. |

### Callbacks
You can hook into the following callbacks:

| Callback | Returns | Description |
| --- | --- | --- |
| onStart | nothing | The very first moment everything is initializing. |
| onFound | {Object} - Video data | When a video - matching with your game - has been found. |
| onReady | {Object} - Player instance | When the HTML5 player is ready to play the video. This callback will only be returned when onStart and onFound have returned before. |
| onError | {Object} - Error data | When any error happens inside of Tubia. |

### Styling/ CSS
The video player will be embedded straight into your web page as a component, so not within an iframe. This means you're free to completely style it to your wishes or even write plugins.