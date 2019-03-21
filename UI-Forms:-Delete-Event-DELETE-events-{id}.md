Delete component can be found inside the Eventlist.js file.
So for this functionality to work I basically implemented a component that allows you to select one or more checkboxes and delete them by click the trash icon.
> /**
>    * Handle select to check or uncheck event
>    */
>   handleOnSelectEvent = itemId => event => {
>     const targetCheck = event.target.checked;

>     this.setState({
>       selectedItemIds: targetCheck
>         ? [...this.state.selectedItemIds, itemId]
>         : this.state.selectedItemIds.filter(id => id !== itemId)
>     });
>   };


When the button is clicked, the 'handlerOnClick' does a fetch to the api along with the delete method that passes in the eventId which removes it from the db. Returns null after event(s) are deleted.

> /**
>    * Delete events
>    */
>   handleDeleteItems = () => {
>     const { selectedItemIds } = this.state;
>     if (selectedItemIds && selectedItemIds.length > 0) {
>       // dispatch an action to remove selected items
>       if (this.props.deleteEvents) {
>         this.props.deleteEvents(selectedItemIds);
>       }

>       const newStateOfSelectedIds = [...selectedItemIds];

>       // Iterate over selected IDs and delete them from API
>       selectedItemIds.forEach((id, i) => {
>         API.del("events", `/events/${id}`);

>         newStateOfSelectedIds.splice(i, 1);

>         return null;
>       });

>       this.setState({
>         selectedItemIds: newStateOfSelectedIds
>       });
>     }
>     return null;
>   };

>   handleEditItems = () => {
>     return null;
>   };

>   handleSaveItems = () => {
>     return null;
>   };

>   handleGetData = () => {
>     return null;
>   };

