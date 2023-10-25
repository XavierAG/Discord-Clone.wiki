`
{
  session: {
    user: { ...currentUser }
  }
  servers: {
    server_id: { ...server }
  }
  channels: {
    channel_id: { ...channel }
  }
  messages: {
    message_id: { ...message },
    channelMessagesState: { ...channel_messages }
  }
}
`