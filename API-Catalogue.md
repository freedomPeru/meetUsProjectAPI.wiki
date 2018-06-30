The endpoints show bellow will show the funcionalities. For more information, please visit the API RAML.

|Name | HTTP Method | Endpoint | Description
|--|--|--|--
| listParticipants | GET  | /participants | List of participants.
| getParticipant| GET| /participants/{participant-id}| Get a participant.
| simulatePlace| POST| /places| List of possible places for meeting.
| getPlace| GET| /places/{place-id}| Get a place for meeting.
| createMeeting|POST|/meetings|Create a meeting.
|listMeetings|GET|/meetings|List of meeting for a certain user.
|getMeeting|GET|/meetings/{meeting-id}|Get a meeting information for a certain user.
|listMeetingInvitations|GET|/meeting-invitations|List meeting invitations for a participant.
|getMeetingInvitation|GET|/meeting-invitations/{meeting-invitation-id}|Get detail of a meeting information.
|modifyMeetingInvitation|PATCH|/meeting-invitations/{meeting-invitation-id}|Update meeting invitation.
