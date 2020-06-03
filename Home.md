# Roadmap
I'm interested in making this as useful as possible in scenarios where video conferencing has bandwidth problems. I will assume that you've figured out a way to do audio. This tool lets the participants engage with each other.

## Future ideas
* A button in the spreadsheet that clears everything out
    * All the tabs except "emotions" need to be cleared after every meeting
    * I'm somewhat interested in a solution where things get saved, but I think the load speed will go way down if these tabs start to fill up
    * **this is done**
* A chart like the one I talk about at [in my blog](https://arundquist.wordpress.com/2019/06/21/app-for-facilitating-calling-on-people/) for the first version of this called "my turn now" that shows information about the meeting like who raised their hands when. 
    * Since I append rows every time a user presses any of the "raise hands" buttons this should be pretty easy to do. I like using google charts apis, but they're hard to save (though great to look at and interact with). 
* A great idea from [this comment](https://arundquist.wordpress.com/2020/04/08/synchronous-meeting-dashboard/#comment-10028) from John Burk. Basically a way for participants to chat with a subset of other participants. 
    * I think I would have the instructor press a button or something to create pairs of students randomly. That would send an event with all the pairings and set them up to only respond to events (chats) that are for them.
    * The audio would still be for everyone, but it reminds of when I do think-pair-share and continue to give hints.
    * **this is done**