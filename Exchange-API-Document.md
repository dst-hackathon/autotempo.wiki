# Find Folder ID for Calendar
First, we need to find out the distinguished folder ID for "calendar"

Example request
```
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
               xmlns:m="http://schemas.microsoft.com/exchange/services/2006/messages"
               xmlns:t="http://schemas.microsoft.com/exchange/services/2006/types">
    <soap:Header>
        <t:RequestServerVersion Version="Exchange2010_SP2"></t:RequestServerVersion>
    </soap:Header>
    <soap:Body>
        <m:GetFolder>
            <m:FolderShape>
                <t:BaseShape>AllProperties</t:BaseShape>
            </m:FolderShape>
            <m:FolderIds>
                <t:DistinguishedFolderId Id="calendar"></t:DistinguishedFolderId>
            </m:FolderIds>
        </m:GetFolder>
    </soap:Body>
</soap:Envelope>
```

Example response
```
<?xml version="1.0" encoding="utf-8"?>
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
    <s:Header>
        <h:ServerVersionInfo MajorVersion="15" MinorVersion="1" MajorBuildNumber="318" MinorBuildNumber="22" Version="V2015_10_05" xmlns:h="http://schemas.microsoft.com/exchange/services/2006/types" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"/>
    </s:Header>
    <s:Body>
        <m:GetFolderResponse xmlns:m="http://schemas.microsoft.com/exchange/services/2006/messages" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:t="http://schemas.microsoft.com/exchange/services/2006/types">
            <m:ResponseMessages>
                <m:GetFolderResponseMessage ResponseClass="Success">
                    <m:ResponseCode>NoError</m:ResponseCode>
                    <m:Folders>
                        <t:CalendarFolder>
                            <t:FolderId Id="AQMkAGU1MzI5MmUxACmAAJzhgAAAA==" ChangeKey="AgAAABYAayAAAAV/x8"/>
                            <t:ParentFolderId Id="AQMkAGU1MzI5MmUxACmAAJzegAAAA==" ChangeKey="AQAAAA=="/>
                            <t:FolderClass>IPF.Appointment</t:FolderClass>
                            <t:DisplayName>Calendar</t:DisplayName>
                            <t:TotalCount>3</t:TotalCount>
                            <t:ChildFolderCount>0</t:ChildFolderCount>
                            <t:EffectiveRights>
                                <t:CreateAssociated>true</t:CreateAssociated>
                                <t:CreateContents>true</t:CreateContents>
                                <t:CreateHierarchy>true</t:CreateHierarchy>
                                <t:Delete>true</t:Delete>
                                <t:Modify>true</t:Modify>
                                <t:Read>true</t:Read>
                                <t:ViewPrivateItems>true</t:ViewPrivateItems>
                            </t:EffectiveRights>
                            <t:PermissionSet>
                                <t:CalendarPermissions>
                                    <t:CalendarPermission>
                                        <t:UserId>
                                            <t:DistinguishedUser>Default</t:DistinguishedUser>
                                        </t:UserId>
                                        <t:CanCreateItems>false</t:CanCreateItems>
                                        <t:CanCreateSubFolders>false</t:CanCreateSubFolders>
                                        <t:IsFolderOwner>false</t:IsFolderOwner>
                                        <t:IsFolderVisible>false</t:IsFolderVisible>
                                        <t:IsFolderContact>false</t:IsFolderContact>
                                        <t:EditItems>None</t:EditItems>
                                        <t:DeleteItems>None</t:DeleteItems>
                                        <t:ReadItems>TimeOnly</t:ReadItems>
                                        <t:CalendarPermissionLevel>FreeBusyTimeOnly</t:CalendarPermissionLevel>
                                    </t:CalendarPermission>
                                    <t:CalendarPermission>
                                        <t:UserId>
                                            <t:DistinguishedUser>Anonymous</t:DistinguishedUser>
                                        </t:UserId>
                                        <t:CanCreateItems>false</t:CanCreateItems>
                                        <t:CanCreateSubFolders>false</t:CanCreateSubFolders>
                                        <t:IsFolderOwner>false</t:IsFolderOwner>
                                        <t:IsFolderVisible>false</t:IsFolderVisible>
                                        <t:IsFolderContact>false</t:IsFolderContact>
                                        <t:EditItems>None</t:EditItems>
                                        <t:DeleteItems>None</t:DeleteItems>
                                        <t:ReadItems>None</t:ReadItems>
                                        <t:CalendarPermissionLevel>None</t:CalendarPermissionLevel>
                                    </t:CalendarPermission>
                                </t:CalendarPermissions>
                            </t:PermissionSet>
                        </t:CalendarFolder>
                    </m:Folders>
                </m:GetFolderResponseMessage>
            </m:ResponseMessages>
        </m:GetFolderResponse>
    </s:Body>
</s:Envelope>
```

# Retrieve appointments
After that, we can use the ID to find the list of appointments

Example request
```
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
               xmlns:m="http://schemas.microsoft.com/exchange/services/2006/messages"
               xmlns:t="http://schemas.microsoft.com/exchange/services/2006/types">
    <soap:Header>
        <t:RequestServerVersion Version="Exchange2010_SP2"></t:RequestServerVersion>
    </soap:Header>
    <soap:Body>
        <m:FindItem Traversal="Shallow">
            <m:ItemShape>
                <t:BaseShape>AllProperties</t:BaseShape>
            </m:ItemShape>
            <m:CalendarView StartDate="2014-11-14T01:41:03Z" EndDate="2015-11-14T01:41:03Z"></m:CalendarView>
            <m:ParentFolderIds>
                <t:FolderId
                        Id="AQMkAGU1MzI5MmUxACmAAJzhgAAAA=="
                        ChangeKey="AgAAABYAayAAAAV/x8"></t:FolderId>
            </m:ParentFolderIds>
        </m:FindItem>
    </soap:Body>
</soap:Envelope>
```

Example response
```
<?xml version="1.0" encoding="utf-8"?>
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
    <s:Header>
        <h:ServerVersionInfo MajorVersion="15" MinorVersion="1" MajorBuildNumber="318" MinorBuildNumber="22" Version="V2015_10_05" xmlns:h="http://schemas.microsoft.com/exchange/services/2006/types" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"/>
    </s:Header>
    <s:Body>
        <m:FindItemResponse xmlns:m="http://schemas.microsoft.com/exchange/services/2006/messages" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:t="http://schemas.microsoft.com/exchange/services/2006/types">
            <m:ResponseMessages>
                <m:FindItemResponseMessage ResponseClass="Success">
                    <m:ResponseCode>NoError</m:ResponseCode>
                    <m:RootFolder TotalItemsInView="1" IncludesLastItemInRange="true">
                        <t:Items>
                            <t:CalendarItem>
                                <t:ItemId Id="AAMkBGAAAAAADvj/R8EGlAR7UlujAAAAAHOG=" ChangeKey="DwAAAEHb1"/>
                                <t:ParentFolderId Id="AQMkAGU1MzI5MmUxACmAAJzhgAAAA==" ChangeKey="AQAAAA=="/>
                                <t:ItemClass>IPM.Appointment</t:ItemClass>
                                <t:Subject>DST Hackathon</t:Subject>
                                <t:Sensitivity>Normal</t:Sensitivity>
                                <t:DateTimeReceived>2015-11-06T09:18:46Z</t:DateTimeReceived>
                                <t:Size>4122</t:Size>
                                <t:Categories>
                                    <t:String>Training</t:String>
                                </t:Categories>
                                <t:Importance>Normal</t:Importance>
                                <t:IsSubmitted>false</t:IsSubmitted>
                                <t:IsDraft>false</t:IsDraft>
                                <t:IsFromMe>false</t:IsFromMe>
                                <t:IsResend>false</t:IsResend>
                                <t:IsUnmodified>false</t:IsUnmodified>
                                <t:DateTimeSent>2015-11-06T09:18:46Z</t:DateTimeSent>
                                <t:DateTimeCreated>2015-11-06T09:18:46Z</t:DateTimeCreated>
                                <t:ReminderDueBy>2015-11-07T02:00:00Z</t:ReminderDueBy>
                                <t:ReminderIsSet>false</t:ReminderIsSet>
                                <t:ReminderMinutesBeforeStart>15</t:ReminderMinutesBeforeStart>
                                <t:HasAttachments>false</t:HasAttachments>
                                <t:Culture>en-US</t:Culture>
                                <t:EffectiveRights>
                                    <t:CreateAssociated>false</t:CreateAssociated>
                                    <t:CreateContents>false</t:CreateContents>
                                    <t:CreateHierarchy>false</t:CreateHierarchy>
                                    <t:Delete>true</t:Delete>
                                    <t:Modify>true</t:Modify>
                                    <t:Read>true</t:Read>
                                    <t:ViewPrivateItems>true</t:ViewPrivateItems>
                                </t:EffectiveRights>
                                <t:LastModifiedName>FIRST LAST</t:LastModifiedName>
                                <t:LastModifiedTime>2015-11-07T06:37:07Z</t:LastModifiedTime>
                                <t:IsAssociated>false</t:IsAssociated>
                                <t:WebClientReadFormQueryString>https://mail.yourcompany.com/owa/?ItemID=AAMkBGAAAAAADvj%2FR8EGlAR7Ug7x4%2BMWiophl5fQqbvkCgvy%2B%3D&amp;exvsurl=1&amp;viewmodel=ICalendarItemDetailsViewModelFactory</t:WebClientReadFormQueryString>
                                <t:WebClientEditFormQueryString>https://mail.yourcompany.com/owa/?ItemID=AAMkBGAAAAAADvj%2FR8EGlAR7Ug7x4%2BMWiophl5fQqbvkCgvy%2B%3D&amp;exvsurl=1&amp;viewmodel=ComposeCalendarItemViewModelFactory</t:WebClientEditFormQueryString>
                                <t:ConversationId Id="AAQkAGU1MzI5MmUxLTljFOpMsoFk1NqezuQ="/>
                                <t:UID>040000008200E00074C5B7101A82E0101736B0534A604F993B31BA28F3BE71</t:UID>
                                <t:DateTimeStamp>2015-11-07T06:37:07Z</t:DateTimeStamp>
                                <t:Start>2015-11-07T02:00:00Z</t:Start>
                                <t:End>2015-11-07T14:00:00Z</t:End>
                                <t:IsAllDayEvent>false</t:IsAllDayEvent>
                                <t:LegacyFreeBusyStatus>Busy</t:LegacyFreeBusyStatus>
                                <t:Location/>
                                <t:IsMeeting>false</t:IsMeeting>
                                <t:IsCancelled>false</t:IsCancelled>
                                <t:IsRecurring>false</t:IsRecurring>
                                <t:MeetingRequestWasSent>false</t:MeetingRequestWasSent>
                                <t:IsResponseRequested>true</t:IsResponseRequested>
                                <t:CalendarItemType>Single</t:CalendarItemType>
                                <t:MyResponseType>Organizer</t:MyResponseType>
                                <t:Organizer>
                                    <t:Mailbox>
                                        <t:Name>FIRST LAST</t:Name>
                                        <t:EmailAddress>/O=YOUR COMPANY/CN=RECIPIENTS/CN=YOU@YOURCOMPANY.COM</t:EmailAddress>
                                        <t:RoutingType>EX</t:RoutingType>
                                        <t:MailboxType>OneOff</t:MailboxType>
                                    </t:Mailbox>
                                </t:Organizer>
                                <t:Duration>PT12H</t:Duration>
                                <t:TimeZone>(UTC+07:00) Bangkok, Hanoi, Jakarta</t:TimeZone>
                                <t:AppointmentSequenceNumber>0</t:AppointmentSequenceNumber>
                                <t:AppointmentState>0</t:AppointmentState>
                                <t:IsOnlineMeeting>false</t:IsOnlineMeeting>
                            </t:CalendarItem>
                        </t:Items>
                    </m:RootFolder>
                </m:FindItemResponseMessage>
            </m:ResponseMessages>
        </m:FindItemResponse>
    </s:Body>
</s:Envelope>
```

Note: Some IDs have been shortened for readability and privacy