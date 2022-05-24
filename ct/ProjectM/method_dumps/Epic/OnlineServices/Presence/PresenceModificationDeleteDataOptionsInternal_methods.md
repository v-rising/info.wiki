Type: PresenceModificationDeleteDataOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptionsInternal
	System.Void set_Records(Epic.OnlineServices.Presence.PresenceModificationDataRecordId[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.PresenceModificationDataRecordIdInternal, Epic.OnlineServices.Presence.PresenceModificationDataRecordId>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptionsInternal
	System.Void Set(Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptions other)

		if (other != 0)
		    Epic.OnlineServices.Presence.PresenceModificationDataRecordId[] Records = other.<Records>k__BackingField

		    this.Records = Records
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptionsInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other == 0)
            goto INSN_18203F713
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local2 = 0

		if (other == 0)
            goto INSN_18203F713
        endif
		  = other.

		this.set_Records()

		INSN_18203F713:
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


