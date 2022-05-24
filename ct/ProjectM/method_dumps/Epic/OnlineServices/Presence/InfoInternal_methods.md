Type: InfoInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	Epic.OnlineServices.Presence.Status get_Status()
		Epic.OnlineServices.Presence.Status m_Status = this.m_Status
		return m_Status



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void set_Status(Epic.OnlineServices.Presence.Status value)
		this.m_Status = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	Epic.OnlineServices.EpicAccountId get_UserId()
		System.IntPtr m_UserId = this.m_UserId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void set_UserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.String get_ProductId()
		System.IntPtr m_ProductId = this.m_ProductId

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void set_ProductId(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.String get_ProductVersion()
		System.IntPtr m_ProductVersion = this.m_ProductVersion

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void set_ProductVersion(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.String get_Platform()
		System.IntPtr m_Platform = this.m_Platform

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void set_Platform(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.String get_RichText()
		System.IntPtr m_RichText = this.m_RichText

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void set_RichText(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	Epic.OnlineServices.Presence.DataRecord[] get_Records()
		System.IntPtr m_Records = this.m_Records

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Presence.DataRecordInternal, Epic.OnlineServices.Presence.DataRecord>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void set_Records(Epic.OnlineServices.Presence.DataRecord[] value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.DataRecordInternal, Epic.OnlineServices.Presence.DataRecord>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.String get_ProductName()
		System.IntPtr m_ProductName = this.m_ProductName

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void set_ProductName(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void Set(Epic.OnlineServices.Presence.Info other)

		if (other != 0)
		    Epic.OnlineServices.Presence.Status Status = other.<Status>k__BackingField
		    this.m_Status = Status

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Presence.DataRecord[] Records = other.<Records>k__BackingField

		    this.Records = Records

		    System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void Set(System.Object other)

		if (constant1 == 0)
		endif
        

		if (other != 0)
            goto INSN_182960795
        endif

		INSN_182960795:
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local3 = 0

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.InfoInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


