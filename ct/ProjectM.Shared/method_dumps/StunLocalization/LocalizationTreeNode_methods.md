Type: LocalizationTreeNode


	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Int32 get_References()
		ulong local2 = 0
		System.Int32 _References = this._References
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Int32 references = local2.References
		    _References += references
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_182589C11
        endif
		return _References
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182589C11:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void set_References(System.Int32 value)
		this._References = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.String get_Text()

		if (this.<IsFolder>k__BackingField == False)
		    System.String text = this.LocalizationData.Text

		    System.String string = text.Replace("
            ", "\n") //(String oldValue, String newValue)

		    System.String string2 = string.Replace("", "\r") //(String oldValue, String newValue)
		    return string2
		endif
        
		return ""
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void set_Text(System.String value)

		if (this.<IsFolder>k__BackingField == False)

		    System.String string = value.Replace("\n", "
            ") //(String oldValue, String newValue)

		    System.String string2 = string.Replace("\r", "") //(String oldValue, String newValue)
		    this.LocalizationData.Text = string2
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.String get_Description()

		if (this.<IsFolder>k__BackingField == False)
		    System.String description = this.LocalizationData.Description

		    System.String string = description.Replace("
            ", "\n") //(String oldValue, String newValue)

		    System.String string2 = string.Replace("", "\r") //(String oldValue, String newValue)
		    return string2
		endif
        
		return ""
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void set_Description(System.String value)

		if (this.<IsFolder>k__BackingField == False)

		    System.String string = value.Replace("
            ", "\n") //(String oldValue, String newValue)

		    System.String string2 = string.Replace("", "\r") //(String oldValue, String newValue)
		    this.LocalizationData.Description = string2
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.String get_GUID()

		if (this.<IsFolder>k__BackingField == False)

		    System.String string = .ToString()
		    return string
		endif
        
		return ""



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Boolean get_ForceEnglish()

		if (this.<IsFolder>k__BackingField == False)
		    System.Boolean forceEnglish = this.LocalizationData.ForceEnglish
		    return forceEnglish
		endif
        
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.String get_CombinedTags()
		. = 18446744073709551614
		ulong local1 = 0

		System.Collections.Generic.List`1<System.String> allTags = this.GetAllTags()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (1 == 0)

		        System.String string = System.String.Concat("", ", ") //(String str0, String str1)
		    endif
            

		    System.String string2 = System.String.Concat("", local1) //(String str0, String str1)
		    System.Collections.Generic.List`1<System.String> _Tags = this._Tags

		    System.Boolean boolean2 = _Tags.Contains(local1) //(T item)

		    if (boolean2 == False)

		        System.String string3 = System.String.Concat(string2, "*") //(String str0, String str1)
		    endif
            

		    .Dispose()

		    if (local18 != 0)
                goto INSN_182589909
            endif
		    return local3
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182589909:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.String get_Path()
		System.String name = this.Name
		StunLocalization.LocalizationTreeNode Parent = this.<Parent>k__BackingField

		if (Parent != 0)
		    System.String name2 = Parent.Name

		    System.String string = System.String.Concat(name2, ".") //(String str0, String str1)
		    ulong local7 = 0

		    System.String string2 = name.Insert(local7, string) //(Int32 startIndex, String value)
		    StunLocalization.LocalizationTreeNode Parent2 = Parent.<Parent>k__BackingField

		    if (Parent2 == 0)
		    endif
            
		    return name
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> get_ChildNodes()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes
		return _ChildNodes



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	StunLocalization.LocalizationTreeNode get_Parent()
		StunLocalization.LocalizationTreeNode Parent = this.<Parent>k__BackingField
		return Parent



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void set_Parent(StunLocalization.LocalizationTreeNode value)
		this.<Parent>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Int32 get_TotalFolderChildren()
		ulong local2 = 0

		if (this.<IsFolder>k__BackingField != local2)
		    System.Int64 local4 = 1
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Int32 totalFolderChildren = local2.TotalFolderChildren
		        local4 += totalFolderChildren
		    endif
            

		    .Dispose()

		    if (local11 != 0)
                goto INSN_182589E21
            endif
		endif
        
		return local2
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182589E21:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Int32 get_TotalNonFolderChildren()
		ulong local2 = 0
		ulong local3 = 0

		if (this.<IsFolder>k__BackingField != local2)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Int32 totalNonFolderChildren = local2.TotalNonFolderChildren
		        local3 += totalNonFolderChildren
		    endif
            

		    .Dispose()

		    if (local10 != 0)
                goto INSN_182589F83
            endif
		    return local3
		endif
        
		System.Int64 local11 = 1
		return local11
		throw new System.NullReferenceException()

		INSN_182589F83:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Boolean get_IsFolder()
		System.Boolean IsFolder = this.<IsFolder>k__BackingField
		return IsFolder



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void set_IsFolder(System.Boolean value)
		this.<IsFolder>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void .ctor(System.String name)
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list..ctor()
		this._ChildNodes = list
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		this._Tags = list2

		base..ctor()
		this.Name = name
		this.<IsFolder>k__BackingField = True
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void SetLocalizationData(StunLocalization.DeveloperLocalizationData localizationData)
		System.Byte byte = localizationData.Guid._d
		this.LocalizationData = constant1
		System.String description = localizationData.Description
		this.LocalizationData = byte
		System.Nullable`1<System.DateTime> timeModified = localizationData.TimeModified
		this.LocalizationData = description
		this.LocalizationData = timeModified
		this.<IsFolder>k__BackingField = False
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void RefreshLocalizationKey()
		ulong local2 = 0
		ulong local3 = 0

		if (this.<IsFolder>k__BackingField == local2)

		    System.String path = this.Path
		    this.LocalizationData = path
		endif
        
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_182588F78
        endif

		local2.RefreshLocalizationKey()

		INSN_182588F78:

		.Dispose()

		if (local11 != 0)
            goto INSN_182588FB9
        endif
		return
		throw new System.NullReferenceException()

		INSN_182588FB9:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void AddChild(StunLocalization.LocalizationTreeNode child)
		child.<Parent>k__BackingField = this
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		_ChildNodes.Add(child) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void SetChildren(System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationTreeNode> children)
		ulong local3 = 0
		ulong local4 = 0

		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = System.Linq.Enumerable.ToList<StunLocalization.LocalizationTreeNode>(children) //(IEnumerable`1 source)
		this._ChildNodes = list
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    local3 += 56
		    local3.m_value = this
		endif
        

		.Dispose()

		if (local10 != 0)
            goto INSN_182589402
        endif
		return
		throw new System.NullReferenceException()

		INSN_182589402:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> GetAllChildren()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list..ctor()

		if (this.<IsFolder>k__BackingField != local3)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> allChildren = local2.GetAllChildren()

		        list.AddRange(allChildren) //(IEnumerable`1 collection)
		    endif
            

		    .Dispose()

		    if (local11 != 0)
                goto INSN_182588375
            endif
		endif
        

		list.Add(this) //(T item)
		return list
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182588375:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> GetAllLeafs()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list..ctor()

		if (this.<IsFolder>k__BackingField != local3)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> allLeafs = local2.GetAllLeafs()

		        list.AddRange(allLeafs) //(IEnumerable`1 collection)
		    endif
            
		    local3 += 1

		    .Dispose()

		    if (constant24 != 0)
                goto INSN_18258874B
            endif

		    if (local3 == 0)
                goto INSN_18258870E
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 80)
                goto INSN_182588725
            endif
		endif
        

		list.Add(this) //(T item)

		INSN_182588725:
		return list
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18258874B:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationTreeNode> GetAllFolders()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list..ctor()

		if (this.<IsFolder>k__BackingField != local3)

		    list.Add(this) //(T item)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationTreeNode> allFolders = local2.GetAllFolders()

		        list.AddRange(allFolders) //(IEnumerable`1 collection)
		    endif
            

		    .Dispose()

		    if (local11 != 0)
                goto INSN_182588539
            endif
		endif
        
		return list
		throw new System.NullReferenceException()

		INSN_182588539:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Collections.Generic.List`1<System.String> GetAllChildKeys()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()

		if (this.<IsFolder>k__BackingField != local3)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Collections.Generic.List`1<System.String> allChildKeys = local2.GetAllChildKeys()

		        list.AddRange(allChildKeys) //(IEnumerable`1 collection)
		    endif
            
		    local3 += 1

		    .Dispose()

		    if (constant24 != 0)
                goto INSN_1825881A5
            endif

		    if (local3 == 0)
                goto INSN_18258815E
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 85)
                goto INSN_18258817F
            endif
		endif
        

		System.String path = this.Path

		list.Add(path) //(T item)

		INSN_18258817F:
		return list
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1825881A5:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Collections.Generic.List`1<System.String> GetLocalTags()
		System.Collections.Generic.List`1<System.String> _Tags = this._Tags
		return _Tags



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void SetIsModified(System.Boolean modified)
		. = 18446744073709551614
		ulong local2 = 0
		this.IsModified = modified
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    local2.SetIsModified(modified) //(Boolean modified)
		endif
        

		.Dispose()

		if (local9 != 0)
            goto INSN_1825895E7
        endif

		if (constant17 == 0)
            goto INSN_1825895CA
        endif
		. = 1
		ulong local10 = 0

		System.DateTime utcNow = System.DateTime.UtcNow
		ulong local12 = 0

		..ctor(utcNow) //(T value)
		this.LocalizationData.TimeModified = local12

		INSN_1825895CA:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1825895E7:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void RemoveChild(System.String childName)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		        System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes2 = this._ChildNodes

		        System.Boolean boolean2 = _ChildNodes2.Remove(local2) //(T item)
		        System.Int32 56 = 56
		    else
		    endif
            

		    .Dispose()

		    if (constant21 != 0)
                goto INSN_182589141
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182589141:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void AddTag(System.String tag)
		System.Collections.Generic.List`1<System.String> _Tags = this._Tags

		System.Boolean boolean = _Tags.Contains(tag) //(T item)

		if (boolean == False)
		    System.Collections.Generic.List`1<System.String> _Tags2 = this._Tags

		    _Tags2.Add(tag) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void RemoveTag(System.String tag)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<System.String> _Tags = this._Tags

		System.Boolean boolean = _Tags.Remove(tag) //(T item)
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)

		    local3.RemoveTag(tag) //(String tag)
		endif
        

		.Dispose()

		if (local12 != 0)
            goto INSN_18258929D
        endif
		return
		throw new System.NullReferenceException()

		INSN_18258929D:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Boolean IsOfTag(System.String tag, System.Boolean includeParents)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		if (local3 == 0)
		    System.Collections.Generic.List`1<System.String> _Tags = this._Tags

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.String string = local3.ToLower()

		        System.String string2 = tag.ToLower()

		        [instruction error - managed method being called is null]

		        if (string2 != 0)
		            local5 += 1
		        else
		            local5 += 1
		        endif
                

		        .Dispose()

		        if (constant22 != 0)
                    goto INSN_182588B25
                endif

		        if (local5 == 0)
                    goto INSN_182588ADD
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 105)
                    goto INSN_182588ADD
                endif

		        INSN_182588ADD:

		        if (constant19 == 0)
                    goto INSN_182588AFB
                endif

		        if (-1 == 0)
                    goto INSN_182588AFB
                endif

		        System.Boolean isOfTag = .IsOfTag()

		        INSN_182588AFB:
		    else
		    endif
            
		    return True
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182588B25:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Boolean IsOfTags(System.String[] tags, System.Boolean includeParents)
		ulong local3 = 0
		System.Int32 length = tags.Length

		if (local3 < length)
		    System.String string = tags[local3]

		    System.Boolean boolean = System.String.Equals(string, "") //(String a, String b)

		    if (boolean == False)

		        System.Boolean isOfTag = this.IsOfTag(string, includeParents) //(String tag, Boolean includeParents)

		        if (isOfTag == False)
                    goto INSN_182588CA7
                endif
		    endif
            
		    local3 += 1

		    INSN_182588CA7:
		    ulong local10 = 0
		    return local10
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Boolean IsOfTagsAny(System.String[] tags, System.Boolean includeParents)
		ulong local3 = 0
		System.Int32 length = tags.Length

		if (local3 < length)
		    System.String string = tags[local3]

		    System.Boolean boolean = System.String.Equals(string, "") //(String a, String b)

		    if (boolean == False)

		        System.Boolean isOfTag = this.IsOfTag(string, includeParents) //(String tag, Boolean includeParents)

		        if (isOfTag != False)
                    goto INSN_182588BD7
                endif
		    endif
            
		    local3 += 1

		    INSN_182588BD7:
		    return True
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Collections.Generic.List`1<System.String> GetAllTags()
		ulong local2 = 0
		System.Collections.Generic.List`1<System.String> _Tags = this._Tags
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor(_Tags) //(IEnumerable`1 collection)
		StunLocalization.LocalizationTreeNode Parent = this.<Parent>k__BackingField

		if (Parent != 0)

		    System.Collections.Generic.List`1<System.String> allTags = Parent.GetAllTags()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Boolean boolean2 = list.Contains(local2) //(T item)

		        if (boolean2 == False)

		            list.Add(local2) //(T item)
		        endif
                

		        .Dispose()

		        if (local13 != 0)
                    goto INSN_18258890A
                endif
		    endif
            
		    return list
		    throw new System.NullReferenceException()

		    INSN_18258890A:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationTreeNode
	System.Void ModifyTag(System.String name, System.String newName)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<System.String> _Tags = this._Tags

		System.Boolean boolean = _Tags.Remove(name) //(T item)

		if (boolean != False)
		    System.Collections.Generic.List`1<System.String> _Tags2 = this._Tags

		    _Tags2.Add(newName) //(T item)
		endif
        
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = this._ChildNodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_182588E0F
        endif

		local3.ModifyTag(name, newName) //(String name, String newName)

		INSN_182588E0F:

		.Dispose()

		if (local13 != 0)
            goto INSN_182588E5A
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182588E5A:


