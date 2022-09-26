
```
store = {
  session: {
       user: {
            userData
       },
  },
  group: {
      [groupId]: {
        groupData,
      },
      list: [],
      GroupDetails: {
         singleGroupDetailData,
         GroupImages,
         Venues,
         Organizer
      },
  },
  event: {
      [eventId]: {
        eventData
      },
      EventDetails: {
          singleEventDetailData,
          Group,
          Venue,
          EventImages
      },
      list,
   },
}
```