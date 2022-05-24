Type: FileMetadata


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.UInt32 get_FileSizeBytes()
		System.UInt32 FileSizeBytes = this.<FileSizeBytes>k__BackingField
		return FileSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.Void set_FileSizeBytes(System.UInt32 value)
		this.<FileSizeBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.String get_MD5Hash()
		System.String MD5Hash = this.<MD5Hash>k__BackingField
		return MD5Hash



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.Void set_MD5Hash(System.String value)
		this.<MD5Hash>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.String get_Filename()
		System.String Filename = this.<Filename>k__BackingField
		return Filename



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.Void set_Filename(System.String value)
		this.<Filename>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.Nullable`1<System.DateTimeOffset> get_LastModifiedTime()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.Void set_LastModifiedTime(System.Nullable`1<System.DateTimeOffset> value)
		this.<LastModifiedTime>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.UInt32 get_UnencryptedDataSizeBytes()
		System.UInt32 UnencryptedDataSizeBytes = this.<UnencryptedDataSizeBytes>k__BackingField
		return UnencryptedDataSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.Void set_UnencryptedDataSizeBytes(System.UInt32 value)
		this.<UnencryptedDataSizeBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.Void Set(System.Nullable`1<Epic.OnlineServices.PlayerDataStorage.FileMetadataInternal> other)

		if ( != 0)

		    T value = .Value
		    this.<FileSizeBytes>k__BackingField = constant7

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<MD5Hash>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Filename>k__BackingField = other

		    T value4 = .Value
		      = .
		    ulong local10 = 0

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<LastModifiedTime>k__BackingField = constant11

		    T value5 = .Value
		    this.<UnencryptedDataSizeBytes>k__BackingField = value5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_182260D29
            endif
		endif
        

		this.Set()
		return

		INSN_182260D29:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.PlayerDataStorage.FileMetadata
	System.Void .ctor()

		base..ctor()
		return


