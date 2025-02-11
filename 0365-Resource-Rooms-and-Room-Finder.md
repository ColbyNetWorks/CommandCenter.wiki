New-Mailbox -Name ConferenceRoomFomo -DisplayName "Conference Room FOMO" -Room
New-DistributionGroup -Name "Conference Rooms" -RoomList
Add-DistributionGroupMember -Identity "Conference Rooms" -Member "Conference Room FOMO"