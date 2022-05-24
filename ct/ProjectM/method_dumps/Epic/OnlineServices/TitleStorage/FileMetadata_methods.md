Type: FileMetadata


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.UInt32 get_FileSizeBytes()
		System.UInt32 FileSizeBytes = this.<FileSizeBytes>k__BackingField
		return FileSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.Void set_FileSizeBytes(System.UInt32 value)
		this.<FileSizeBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.String get_MD5Hash()
		System.String MD5Hash = this.<MD5Hash>k__BackingField
		return MD5Hash



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.Void set_MD5Hash(System.String value)
		this.<MD5Hash>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.String get_Filename()
		System.String Filename = this.<Filename>k__BackingField
		return Filename



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.Void set_Filename(System.String value)
		this.<Filename>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.UInt32 get_UnencryptedDataSizeBytes()
		System.UInt32 UnencryptedDataSizeBytes = this.<UnencryptedDataSizeBytes>k__BackingField
		return UnencryptedDataSizeBytes



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.Void set_UnencryptedDataSizeBytes(System.UInt32 value)
		this.<UnencryptedDataSizeBytes>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.Void Set(System.Nullable`1<Epic.OnlineServices.TitleStorage.FileMetadataInternal> other)

		if ( != 0)

		    T value = .Value
		    this.<FileSizeBytes>k__BackingField = constant9

		    T value2 = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<MD5Hash>k__BackingField = local5

		    T value3 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Filename>k__BackingField = local9

		    T value4 = .Value
		      = .
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1822611C3
            endif
		endif
        

		T value = .Value
		this.<FileSizeBytes>k__BackingField = constant19

		T value2 = .Value
		  = .
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<MD5Hash>k__BackingField = FileMetadataInternal

		T value3 = .Value
		  = .

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Filename>k__BackingField = FileMetadataInternal

		T value4 = .Value
		  = .
		return

		INSN_1822611C3:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.TitleStorage.FileMetadata
	System.Void .ctor()

		base..ctor()
		return


