Type: FileMetadataInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.UInt32 get_FileSizeBytes()
		System.UInt32 m_FileSizeBytes = this.m_FileSizeBytes
		return m_FileSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.Void set_FileSizeBytes(System.UInt32 value)
		this.m_FileSizeBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.String get_MD5Hash()
		System.IntPtr m_MD5Hash = this.m_MD5Hash

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.Void set_MD5Hash(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.String get_Filename()
		System.IntPtr m_Filename = this.m_Filename

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.Void set_Filename(System.String value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.Nullable`1<System.DateTimeOffset> get_LastModifiedTime()
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.m_ApiVersion = local1
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.Void set_LastModifiedTime(System.Nullable`1<System.DateTimeOffset> value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.UInt32 get_UnencryptedDataSizeBytes()
		System.UInt32 m_UnencryptedDataSizeBytes = this.m_UnencryptedDataSizeBytes
		return m_UnencryptedDataSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.Void set_UnencryptedDataSizeBytes(System.UInt32 value)
		this.m_UnencryptedDataSizeBytes = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.Void Set(Epic.OnlineServices.PlayerDataStorage.FileMetadata other)

		if (other != 0)
		    System.UInt32 FileSizeBytes = other.<FileSizeBytes>k__BackingField
		    this.m_FileSizeBytes = FileSizeBytes

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.Nullable`1<System.DateTimeOffset> LastModifiedTime = other.<LastModifiedTime>k__BackingField

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet()
		    System.UInt32 UnencryptedDataSizeBytes = other.<UnencryptedDataSizeBytes>k__BackingField
		    this.m_UnencryptedDataSizeBytes = UnencryptedDataSizeBytes
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


