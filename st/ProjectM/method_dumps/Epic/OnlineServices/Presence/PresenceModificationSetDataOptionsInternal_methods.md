Type: PresenceModificationSetDataOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationSetDataOptionsInternal
	System.Void set_Records(Epic.OnlineServices.Presence.DataRecord[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.DataRecordInternal, Epic.OnlineServices.Presence.DataRecord>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationSetDataOptionsInternal
	System.Void Set(Epic.OnlineServices.Presence.PresenceModificationSetDataOptions other)

		if (other != 0)
		    Epic.OnlineServices.Presence.DataRecord[] Records = other.<Records>k__BackingField

		    this.Records = Records
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationSetDataOptionsInternal
	System.Void Set(System.Object other)

		if (other != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (other != 0)
		          = other.

		        this.set_Records()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationSetDataOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


