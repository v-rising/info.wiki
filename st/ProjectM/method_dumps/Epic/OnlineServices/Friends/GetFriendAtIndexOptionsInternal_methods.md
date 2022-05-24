Type: GetFriendAtIndexOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.GetFriendAtIndexOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.GetFriendAtIndexOptionsInternal
	System.Void set_Index(System.Int32 value)
		this.m_Index = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.GetFriendAtIndexOptionsInternal
	System.Void Set(Epic.OnlineServices.Friends.GetFriendAtIndexOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Int32 Index = other.<Index>k__BackingField
		    this.m_Index = Index
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.GetFriendAtIndexOptionsInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other != 0)
            goto INSN_181996115
        endif

		INSN_181996115:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.GetFriendAtIndexOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


