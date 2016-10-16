# AjaxModule
I need data.
I need data..
I need data...

If your web app talks like this, it might also need an `AjaxModule`. This simple little module will make requests to the backend at a defined interval. It is easily extendable, and recommended to do so. 

If used as a simple object, your app can listen to the same-named `jQuery` AJAX events, `done`, `fail`, and `always`.
```js
var scoreboard = new AjaxModule({
   request : Server.getLatestScores,
   interval : 25000
})
.on('done', function(data){
   app.updateScoreBoard(data);
})
.on('fail', function(){
   app.showSyncError();
});
```

If extended as a class, take advantage of the built in callbacks and overridable data processing.
```js
class ScoreBoard extends AjaxModule {
   constructor(){
      // instead of a defined request function,
      // you could pass in options for $.ajax
      super({
         url : '/score/latest/',
         data : {teams:'all'}
      }); 
      // renders the scores
      this.displayBoard = new DisplayBoard();
      return this;
   }

   // done callback
   _done(data){
      var scoreData = this._processData(data);
      this.displayBoard.render(scoreData);
   }

   // raw data is always saved to _cachedData
   // just in case the original data needs to be used
   _processData(data){
      data.mapleLeafs += 2;
      data.habs = 0;
      return data;
   }
}
```