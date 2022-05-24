Type: FileUserList


	Generated Pseudocode:

	Declaring Type: ProjectM.FileUserList
	System.Void .ctor(System.String fileName)
		System.Collections.Generic.HashSet`1<System.UInt64> hashSet = new System.Collections.Generic.HashSet`1<System.UInt64>()

		hashSet..ctor()
		this._Set = hashSet

		base..ctor()
		System.String gameSettingsDefaultFolder = ProjectM.Shared.SettingsConstants.GameSettingsDefaultFolder

		System.String string = System.IO.Path.Combine(gameSettingsDefaultFolder, fileName) //(String path1, String path2)
		System.IO.FileInfo fileInfo = new System.IO.FileInfo()

		fileInfo..ctor(string) //(String fileName)
		this._FileInfo = fileInfo
		System.IO.FileInfo _FileInfo = this._FileInfo

		System.Boolean exists = _FileInfo.Exists

		if (exists != False)

		    this.Refresh()
		    return
		endif
        

		this.Save()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FileUserList
	System.Void Refresh()
		System.Collections.Generic.HashSet`1<System.UInt64> _Set = this._Set

		_Set.Clear()
		System.IO.FileInfo _FileInfo = this._FileInfo

		_FileInfo.Refresh()
		System.IO.FileInfo _FileInfo2 = this._FileInfo

		System.Boolean exists = _FileInfo2.Exists

		if (exists != False)
		    System.IO.FileInfo _FileInfo3 = this._FileInfo

		    System.String fullName = _FileInfo3.FullName

		    System.String[] stringArray = System.IO.File.ReadAllLines(fullName) //(String path)
		    ulong local11 = 0
		    ulong local12 = 0
		    System.Int32 length = stringArray.Length

		    if (local11 < length)
		        System.String string = stringArray[local12]

		        System.Boolean boolean = System.UInt64.TryParse(string, local2) //(String s, UInt64& result)

		        if (boolean != False)
		            System.Collections.Generic.HashSet`1<System.UInt64> _Set2 = this._Set

		            System.Boolean boolean2 = _Set2.Add(local2) //(T item)
		        endif
                
		        local12 += 1
		    endif
            
		    System.IO.FileInfo _FileInfo4 = this._FileInfo

		    System.String fullName2 = _FileInfo4.FullName

		    System.String fullPath = System.IO.Path.GetFullPath(fullName2) //(String path)
		    System.Collections.Generic.HashSet`1<System.UInt64> _Set3 = this._Set

		    System.String string2 = System.String.Join<System.UInt64>("
            ", _Set3) //(String separator, IEnumerable`1 values)

		    System.String string3 = System.String.Concat("Loaded FileUserList from: ", fullPath, ". Content:", string2) //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.Log(string3) //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FileUserList
	System.Void Save()
		System.IO.FileInfo _FileInfo = this._FileInfo

		System.IO.DirectoryInfo directory = _FileInfo.Directory

		if (directory != 0)

		    directory.Create()
		endif
        
		System.IO.FileInfo _FileInfo2 = this._FileInfo

		System.String fullName = _FileInfo2.FullName

		System.String fullPath = System.IO.Path.GetFullPath(fullName) //(String path)

		System.String string = System.String.Concat("Saved FileUserList to: ", fullPath) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		System.IO.FileInfo _FileInfo3 = this._FileInfo

		System.String fullName2 = _FileInfo3.FullName
		System.Collections.Generic.HashSet`1<System.UInt64> _Set = this._Set
		System.Func`2<System.UInt64,System.String> <>9__4_0 = ProjectM.FileUserList/<>c.<>9__4_0

		if (<>9__4_0 != 0)
            goto INSN_1829D5915
        endif
		ProjectM.FileUserList/<>c <>c = ProjectM.FileUserList/<>c.<>9
		System.Func`2<System.UInt64,System.String> func = new System.Func`2<System.UInt64,System.String>()

		func..ctor(<>c, {'<Save>b__4_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.FileUserList/<>c.<>9 = func

		INSN_1829D5915:

		System.Collections.Generic.IEnumerable`1<System.UInt64> iEnumerable = System.Linq.Enumerable.Select<System.UInt64, System.String>(_Set, func) //(IEnumerable`1 source, Func`2 selector)

		System.IO.File.WriteAllLines(fullName2, iEnumerable) //(String path, IEnumerable`1 contents)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FileUserList
	System.Void Add(System.UInt64 item)
		System.Collections.Generic.HashSet`1<System.UInt64> _Set = this._Set

		System.Boolean boolean = _Set.Add(item) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FileUserList
	System.Void Remove(System.UInt64 item)
		System.Collections.Generic.HashSet`1<System.UInt64> _Set = this._Set

		System.Boolean boolean = _Set.Remove(item) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FileUserList
	System.Boolean Contains(System.UInt64 item)
		System.Collections.Generic.HashSet`1<System.UInt64> _Set = this._Set

		System.Boolean boolean = _Set.Contains(item) //(T item)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FileUserList
	System.Collections.Generic.IEnumerator`1<System.UInt64> GetEnumerator()
		System.Collections.Generic.HashSet`1<System.UInt64> _Set = this._Set
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2

		    if (local2 == local3)
                goto INSN_1829D5454
            endif
		    local2 += 1
		endif
        

		System.Collections.IEnumerator enumerator = _Set.GetEnumerator()
		return enumerator

		INSN_1829D5454:
		 += IEnumerable`1
		enumerator += constant5
		  = enumerator.

		System.Collections.IEnumerator enumerator2 = _Set.GetEnumerator()
		return enumerator2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FileUserList
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()
		System.Collections.Generic.HashSet`1<System.UInt64> _Set = this._Set
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2

		    if (local2 == local3)
                goto INSN_1829D5454
            endif
		    local2 += 1
		endif
        

		System.Collections.IEnumerator enumerator = _Set.GetEnumerator()
		return enumerator

		INSN_1829D5454:
		 += IEnumerable`1
		enumerator += constant5
		  = enumerator.

		System.Collections.IEnumerator enumerator2 = _Set.GetEnumerator()
		return enumerator2
		throw new System.NullReferenceException()


