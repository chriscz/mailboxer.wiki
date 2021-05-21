## How do I use multiple attachments?
```ruby
current_user.send_message(@recipient, params[:message][:body], params[:message][:subject], true, params[:message][:attachments]).conversation

current_user.reply_to_conversation(@conversation, params[:body], nil, true, true, params[:attachments])
```

```erb
<h2><%= @sender_name %> sent you a new message:</h2>
<hr>
<p><%= simple_format @message.body %></p>
<% if @message.attachments.attached? %>
  <p><strong>Attachments:</strong></p>
  <ul>
    <% @message.attachments.each do |attachment| %>
      <li><%= link_to attachment.filename, rails_blob_url(attachment, disposition: 'attachment') %></li>
    <% end %>
  </ul>
<% end %>
```
