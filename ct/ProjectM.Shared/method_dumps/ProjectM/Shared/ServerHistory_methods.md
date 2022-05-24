Type: ServerHistory


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ServerHistory
	static System.Boolean TryGetServerHistory(System.UInt64 platformId, ProjectM.Shared.ServerHistory& serverHistory)
		System.String filePath = ProjectM.Shared.ServerHistory.FilePath

		System.Boolean boolean = System.IO.File.Exists(filePath) //(String path)

		if (boolean == False)
		else
		    System.String filePath2 = ProjectM.Shared.ServerHistory.FilePath

		    System.String string = System.IO.File.ReadAllText(filePath2) //(String path)

		    ProjectM.Shared.ServerHistory serverHistory = Newtonsoft.Json.JsonConvert.DeserializeObject<ProjectM.Shared.ServerHistory>(string) //(String value)
		    serverHistory. = serverHistory
		    //UNKNOWN CLASS OFFSET READ HERE
		    System.UInt64 platformId = serverHistory.PlatformId
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local12 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != platformId)
		        //UNKNOWN CLASS OFFSET READ HERE
		    else
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        Stunlock.Network.ConnectAddress invalid = Stunlock.Network.ConnectAddress.Invalid
		          = invalid.
		        System.Byte byte0028 = invalid.Address.bytes.byte0028

		        System.Boolean boolean2 = Stunlock.Network.ConnectAddress.op_Equality()

		        if (boolean2 != False)
		        endif
                
		        //UNKNOWN CLASS OFFSET READ HERE

		        Unity.Collections.ListExtensions.RemoveAtSwapBack<ProjectM.Shared.ServerHistoryEntry>()
		        return True
		    endif
            
		    ProjectM.Shared.ServerHistory serverHistory2 = new ProjectM.Shared.ServerHistory()
		    System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> list = new System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry>()

		    list..ctor()
		    serverHistory2.Entries = list

		    serverHistory2..ctor()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ServerHistory
	static System.Void AddToHistory(System.UInt64 platformId, ProjectM.Shared.ServerHistoryEntry newEntry)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.Shared.ServerHistory.TryGetServerHistory(platformId, local2) //(UInt64 platformId, ServerHistory& serverHistory)

		if (boolean == False)
		      = local2.
		else
		    System.Int64 local5 = 32
		      = local2.
		      = platformId.

		    if (local2 < platformId)
		        ulong local6 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = platformId.
		          = local6.
		        System.String sessionGUID = newEntry.SessionGUID

		        System.Boolean boolean2 = local6.Equals(sessionGUID) //(String value)

		        if (boolean2 == False)
		            local2 += 1
		            local5 += 8
		        endif
                
		          = local2.

		        local6.set_Item(local2, newEntry) //(Int32 index, T value)
		    else
		    endif
            

		    platformId.Add(newEntry) //(T item)
		endif
        
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.Boolean boolean3 = System.IO.Directory.Exists(gameSettingsLocalFolder) //(String path)

		if (boolean3 != False)
            goto INSN_1822A7C24
        endif
		System.String gameSettingsLocalFolder2 = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(gameSettingsLocalFolder2) //(String path)

		INSN_1822A7C24:
		System.String filePath = ProjectM.Shared.ServerHistory.FilePath

		System.String string = Newtonsoft.Json.JsonConvert.SerializeObject(local2) //(Object value)

		System.IO.File.WriteAllText(filePath, string) //(String path, String contents)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ServerHistory
	System.Boolean SessionExists(System.String entrySessionId)
		System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries = this.Entries
		System.Int32 _size = entries._size
		System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries2 = this.Entries
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = entries2._items
		 local7 = _items[]
		  = .

		[instruction error - managed method being called is null]

		if (_items != 0)
		    System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries3 = this.Entries
		    System.UInt64 platformId = this.PlatformId

		    if ("{il2cpp array field local6->}" == platformId)
                goto INSN_1822A7FDF
            endif
		    System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries4 = this.Entries

		    if ("{il2cpp array field local6->}" == 0)
                goto INSN_1822A7FDF
            endif
		endif
        
		ulong local12 = 0
		return local12

		INSN_1822A7FDF:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ServerHistory
	System.Void RemoveFromHistory(System.String sessionId)
		System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries = this.Entries
		System.Int32 _size = entries._size
		System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries2 = this.Entries
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = entries2._items
		 local7 = _items[]
		  = .

		[instruction error - managed method being called is null]

		if (_items != 0)
		    System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries3 = this.Entries
		    System.UInt64 platformId = this.PlatformId

		    if ("{il2cpp array field local6->}" != platformId)
		        System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries4 = this.Entries

		        if ("{il2cpp array field local6->}" != 0)
                    goto INSN_1822A7E20
                endif
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries5 = this.Entries
		    _items. = 1
		    System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> entries6 = this.Entries

		    entries6.set_Item()
		endif
        
		System.String filePath = ProjectM.Shared.ServerHistory.FilePath

		System.String string = Newtonsoft.Json.JsonConvert.SerializeObject(this) //(Object value)

		System.IO.File.WriteAllText(filePath, string) //(String path, String contents)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ServerHistory
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry> list = new System.Collections.Generic.List`1<ProjectM.Shared.ServerHistoryEntry>()

		list..ctor()
		this.Entries = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.ServerHistory
	static System.Void .cctor()
		System.String gameSettingsLocalFolder = ProjectM.Shared.SettingsConstants.GameSettingsLocalFolder

		System.String string = System.IO.Path.Combine(gameSettingsLocalFolder, "ServerHistory.json") //(String path1, String path2)
		ProjectM.Shared.ServerHistory.FilePath = string


