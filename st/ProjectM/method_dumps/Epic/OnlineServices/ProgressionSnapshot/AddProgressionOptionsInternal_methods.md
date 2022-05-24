Type: AddProgressionOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptionsInternal
	System.Void set_SnapshotId(System.UInt32 value)
		this.m_SnapshotId = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptionsInternal
	System.Void set_Key(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptionsInternal
	System.Void set_Value(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptionsInternal
	System.Void Set(Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptions other)

		if (other != 0)
		    System.UInt32 SnapshotId = other.<SnapshotId>k__BackingField
		    this.m_SnapshotId = SnapshotId

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


