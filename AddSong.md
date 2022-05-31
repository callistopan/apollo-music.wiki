## In this component we can add Songs to our Application

* TextField for URL
     *  We can add youtube or sound cloud URL
     *  On change we setUrl(value)
* Button to add a song 
     *  Initially the button is disabled as it will only active when playable music is added to the application
     *  Have a plus icon at the end
     * On clicking this button we call setDialog(true)



***

(When the playable song link is added to text area)
* Dialog
   * DialogTitle
   * DialogContent
       * Image
       * Title
       * Artist
       * Thumbnail
   * DialogActions
       * Cancel
       * Addsong


***
 ## Functions
* UseEffect()  
    * If the URL changes as we add the URL, Set playable to true if it is playable
* handleChangeSong(event) 
    *If any of the song details change we setSong()
* handleEditSong({player})
    *We extract song data from youtube or soundcloud

