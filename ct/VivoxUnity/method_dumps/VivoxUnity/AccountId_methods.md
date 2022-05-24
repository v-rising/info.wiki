Type: AccountId


	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.Void .ctor(System.String uri, System.String displayname)
		ulong local3 = 0

		base..ctor()

		[instruction error - managed method being called is null]

		if ("." == 0)
		    System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex()

		    regex..ctor("sip:.([^.]+).([^@]+).@([^@]+)") //(String pattern)

		    System.Text.RegularExpressions.MatchCollection matchCollection = regex.Matches(uri) //(String input)

		    if (matchCollection == 0)
                goto INSN_183483702
            endif

		    System.Int32 count = matchCollection.Count

		    if (count != 1)
                goto INSN_183483702
            endif
		    ulong local12 = 0

		    System.Text.RegularExpressions.Match item = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups = item.Groups

		    System.Int32 count2 = groups.Count

		    if (count2 != 4)
                goto INSN_183483702
            endif
		    ulong local17 = 0

		    System.Text.RegularExpressions.Match item2 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups2 = item2.Groups

		    System.Text.RegularExpressions.Group item3 = groups2.Item

		    System.String value = item3.Value

		    [instruction error - managed method being called is null]

		    if (value != 0)
                goto INSN_18348366C
            endif
		    local3 += 1
		    ulong local25 = 0

		    System.Text.RegularExpressions.Match item4 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups3 = item4.Groups
		    System.Int32 2 = 2

		    System.Text.RegularExpressions.Group item5 = groups3.Item

		    System.String value2 = item5.Value

		    System.Boolean isValidName = this.IsValidName(value2) //(String name)

		    if (isValidName == False)
                goto INSN_183483611
            endif
		    System.String[] local34 = new System.String[5]
		    local34[0] = "."
		    ulong local35 = 0

		    System.Text.RegularExpressions.Match item6 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups4 = item6.Groups
		    System.Int32 1 = 1

		    System.Text.RegularExpressions.Group item7 = groups4.Item

		    System.String value3 = item7.Value
		    local34[1] = value3
		    local34[2] = "."
		    ulong local42 = 0

		    System.Text.RegularExpressions.Match item8 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups5 = item8.Groups
		    System.Int32 2 = 2

		    System.Text.RegularExpressions.Group item9 = groups5.Item

		    System.String value4 = item9.Value
		    local34[3] = value4
		    local34[4] = "."

		    System.String string = System.String.Concat(local34) //(String[] values)

		    [instruction error - managed method being called is null]

		    if (string == 0)
		        ulong local52 = 0

		        System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		        System.Byte[] bytes = uTF8.GetBytes(displayname) //(String s)
		    endif
            
		    ulong local55 = 0

		    System.Text.RegularExpressions.Match item10 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups6 = item10.Groups
		    System.Int32 1 = 1

		    System.Text.RegularExpressions.Group item11 = groups6.Item

		    System.String value5 = item11.Value
		    this._issuer = value5
		    ulong local62 = 0

		    System.Text.RegularExpressions.Match item12 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups7 = item12.Groups
		    System.Int32 2 = 2

		    System.Text.RegularExpressions.Group item13 = groups7.Item

		    System.String value6 = item13.Value
		    this._name = value6
		    ulong local69 = 0

		    VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		    System.String defaultRealm = instance.defaultRealm

		    [instruction error - managed method being called is null]

		    if (instance == 0)
                goto INSN_183483423
            endif
		    ulong local73 = 0

		    System.Text.RegularExpressions.Match item14 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups8 = item14.Groups
		    System.Int32 3 = 3

		    System.Text.RegularExpressions.Group item15 = groups8.Item

		    System.String value7 = item15.Value

		    INSN_183483423:
		    ulong local80 = 0

		    VivoxUnity.VxClient instance2 = VivoxUnity.VxClient.Instance
		    System.String defaultRealm2 = instance2.defaultRealm
		    this._domain = defaultRealm2
		    this._displayname = displayname
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.Void .ctor(System.String issuer, System.String name, System.String domain, System.String displayname, System.String[] spokenLanguages, System.String environmentId)
		ulong local7 = 0
		ulong local8 = 0

		base.FieldGetter(local8, name, domain) //(String typeName, String fieldName, Object& val)

		[instruction error - managed method being called is null]

		if ("." == 0)

		    [instruction error - managed method being called is null]

		    if ("." != 0)
                goto INSN_183482E62
            endif

		    [instruction error - managed method being called is null]

		    if ("." != 0)
                goto INSN_183482E19
            endif

		    [instruction error - managed method being called is null]

		    if ("." == 0)

		        System.String string = .Replace("-", "") //(String oldValue, String newValue)
		        this._environmentId = string
		    endif
            
		    System.Int32 4 = 4

		    System.Int32 int32 = domain.IndexOf(".", 4) //(String value, StringComparison comparisonType)

		    if (int32 <= 0)
                goto INSN_183482D88
            endif

		    System.Boolean isValidName = this.IsValidName(name) //(String name)

		    if (isValidName == False)
                goto INSN_183482CFA
            endif
		    System.String[] local19 = new System.String[5]
		    local19[0] = "."
		    local19[1] = issuer
		    local19[2] = "."
		    local19[3] = name
		    local19[4] = "."

		    System.String string2 = System.String.Concat(local19) //(String[] values)

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1834829AA
            endif
		    ulong local23 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.Byte[] bytes = uTF8.GetBytes()

		    INSN_1834829AA:

		    if (constant49 == 0)
                goto INSN_183482A3F
            endif

		    if (local7 >= bytes)
                goto INSN_183482A37
            endif

		    System.String string3 = local7.Replace(" ", "") //(String oldValue, String newValue)

		    if (string3 == 0)
                goto INSN_183482A1A
            endif

		    if (string3 == 0)
                goto INSN_183482C1F
            endif

		    INSN_183482A1A:
		    local7 += 1

		    INSN_183482A37:

		    INSN_183482A3F:
		    this._issuer = issuer
		    this._name = name
		    ulong local28 = 0

		    VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		    System.String defaultRealm = instance.defaultRealm

		    [instruction error - managed method being called is null]

		    if (instance != 0)
                goto INSN_183482A90
            endif
		    ulong local32 = 0

		    VivoxUnity.VxClient instance2 = VivoxUnity.VxClient.Instance
		    System.String defaultRealm2 = instance2.defaultRealm

		    INSN_183482A90:
		    this._domain = defaultRealm2
		    this._displayname = 0
		    this._spokenLanguages = 0
		    return
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("issuer") //(String paramName)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.String get_Name()
		System.String _name = this._name
		return _name



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.String[] get_SpokenLanguages()
		System.String[] _spokenLanguages = this._spokenLanguages

		if (_spokenLanguages == 0)
		endif
        
		return _spokenLanguages



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.String get_AccountName()
		System.String _name = this._name

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_name) //(String value)

		if (isNullOrEmpty != False)
		    System.String _domain = this._domain

		    System.Boolean isNullOrEmpty2 = System.String.IsNullOrEmpty(_domain) //(String value)

		    if (isNullOrEmpty2 != False)
		        System.String _issuer = this._issuer

		        System.Boolean isNullOrEmpty3 = System.String.IsNullOrEmpty(_issuer) //(String value)

		        if (isNullOrEmpty3 != False)
		            return ""
		        endif
                
		        System.String _environmentId = this._environmentId

		        System.Boolean isNullOrEmpty4 = System.String.IsNullOrEmpty(_environmentId) //(String value)

		        if (isNullOrEmpty4 == False)
                    goto INSN_18348398B
                endif
		        System.String[] local13 = new System.String[5]

		        if ("." == 0)
                    goto INSN_18348387C
                endif

		        if ("." == 0)
                    goto INSN_183483B7E
                endif

		        INSN_18348387C:
		        local13[0] = "."
		        System.String _issuer2 = this._issuer

		        if (_issuer2 == 0)
                    goto INSN_1834838B6
                endif

		        if ("." == 0)
                    goto INSN_183483B9E
                endif

		        INSN_1834838B6:
		        local13[1] = _issuer2

		        if ("." == 0)
                    goto INSN_1834838FA
                endif

		        if ("." == 0)
                    goto INSN_183483BBE
                endif

		        INSN_1834838FA:
		        local13[2] = "."
		        System.String _name2 = this._name

		        if (_name2 == 0)
                    goto INSN_183483934
                endif

		        if ("." == 0)
                    goto INSN_183483BDE
                endif

		        INSN_183483934:
		        local13[3] = _name2

		        if ("." == 0)
                    goto INSN_183483978
                endif

		        if ("." == 0)
                    goto INSN_183483BFE
                endif

		        INSN_183483978:

		        INSN_18348398B:
		          = new [7]

		        if ("." == 0)
                    goto INSN_1834839CC
                endif

		        if ("." == 0)
                    goto INSN_183483C1E
                endif

		        INSN_1834839CC:
		          = _name2.

		        if (_issuer2 == 0)
                    goto INSN_183483A06
                endif

		        if ("." == 0)
                    goto INSN_183483C3E
                endif

		        INSN_183483A06:
		        _issuer2. = _issuer2

		        if ("." == 0)
                    goto INSN_183483A4A
                endif
		          = _issuer2.

		        if ("." == 0)
                    goto INSN_183483C5E
                endif

		        INSN_183483A4A:
		          = _name2.

		        if (_issuer2 == 0)
                    goto INSN_183483A84
                endif

		        if ("." == 0)
                    goto INSN_183483C7E
                endif

		        INSN_183483A84:
		        _issuer2. = _issuer2

		        if ("." == 0)
                    goto INSN_183483AC8
                endif
		          = _issuer2.

		        if ("." == 0)
                    goto INSN_183483C9E
                endif

		        INSN_183483AC8:
		          = _name2.

		        if (_name2 == 0)
                    goto INSN_183483B02
                endif

		        if ("." == 0)
                    goto INSN_183483CBE
                endif

		        INSN_183483B02:
		        _name2. = _name2

		        if ("." == 0)
                    goto INSN_183483B46
                endif
		          = _name2.

		        if ("." == 0)
                    goto INSN_183483CDE
                endif

		        INSN_183483B46:

		        System.String string = System.String.Concat()
		        return string
		        throw new System.NullReferenceException()

		        INSN_183483B7E:

		        INSN_183483B9E:

		        INSN_183483BBE:

		        INSN_183483BDE:

		        INSN_183483BFE:

		        INSN_183483C1E:

		        INSN_183483C3E:

		        INSN_183483C5E:

		        INSN_183483C7E:

		        INSN_183483C9E:

		        INSN_183483CBE:

		        INSN_183483CDE:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.String get_DisplayName()
		System.String _displayname = this._displayname

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_displayname) //(String value)

		if (isNullOrEmpty != False)
		    System.String _name = this._name
		    return _name
		endif
        
		System.String _displayname2 = this._displayname
		return _displayname2



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.Boolean Equals(System.Object obj)

		System.Type type = base.GetType()

		System.Type type2 = obj.GetType()

		System.Boolean boolean = System.Type.op_Inequality(type, type2) //(Type left, Type right)

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local8 = 0

		    if (obj == 0)
                goto INSN_183481EA4
            endif
		      = obj.
		    System.String _domain = this._domain

		    [instruction error - managed method being called is null]

		    if (local8 != 0)
		          = obj.
		        System.String _name = this._name

		        [instruction error - managed method being called is null]

		        if (local8 != 0)
		              = obj.
		            System.String _issuer = this._issuer

		            [instruction error - managed method being called is null]
		            return local8
		        endif
                
		        ulong local16 = 0
		        return local16

		        INSN_183481EA4:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.Boolean Equals(VivoxUnity.AccountId other)
		System.String _domain = other._domain
		System.String _domain2 = this._domain

		System.Boolean boolean = System.String.Equals(_domain2, _domain) //(String a, String b)

		if (boolean != False)
		    System.String _name = other._name
		    System.String _name2 = this._name

		    System.Boolean boolean2 = System.String.Equals(_name2, _name) //(String a, String b)

		    if (boolean2 != False)
		        System.String _issuer = other._issuer
		        System.String _issuer2 = this._issuer

		        System.Boolean boolean3 = System.String.Equals(_issuer2, _issuer) //(String a, String b)
		        return boolean3
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.Int32 GetHashCode()
		ulong local1 = 0
		System.String _domain = this._domain

		if (_domain != 0)

		    System.Int32 hashCode = _domain.GetHashCode()
		else
		endif
        
		System.String _name = this._name

		if (_name == 0)
            goto INSN_183481F75
        endif

		System.Int32 hashCode2 = _name.GetHashCode()

		INSN_183481F75:
		System.String _issuer = this._issuer
		System.Int64 local7 = local1 * 397

		if (_issuer == 0)
            goto INSN_183481F98
        endif

		System.Int32 hashCode3 = _issuer.GetHashCode()

		INSN_183481F98:
		System.Int64 local9 = local7 * 397
		return local9



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.Boolean get_IsEmpty()
		System.String _name = this._name

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_name) //(String value)

		if (isNullOrEmpty != False)
		    System.String _domain = this._domain

		    System.Boolean isNullOrEmpty2 = System.String.IsNullOrEmpty(_domain) //(String value)

		    if (isNullOrEmpty2 != False)
		        System.String _issuer = this._issuer

		        System.Boolean isNullOrEmpty3 = System.String.IsNullOrEmpty(_issuer) //(String value)
		        return isNullOrEmpty3
		    endif
            
		    ulong local10 = 0
		    return local10



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	static System.Boolean IsNullOrEmpty(VivoxUnity.AccountId id)

		if (id == 0)
		    return True
		endif
        
		System.String _name = id._name

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_name) //(String value)

		if (isNullOrEmpty == False)
            goto INSN_183482004
        endif
		System.String _domain = id._domain

		System.Boolean isNullOrEmpty2 = System.String.IsNullOrEmpty(_domain) //(String value)

		if (isNullOrEmpty2 == False)
            goto INSN_183482004
        endif
		System.String _issuer = id._issuer

		System.Boolean isNullOrEmpty3 = System.String.IsNullOrEmpty(_issuer) //(String value)
		return isNullOrEmpty3

		INSN_183482004:
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.String ToString()
		System.String _name = this._name

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_name) //(String value)

		if (isNullOrEmpty != False)
		    System.String _domain = this._domain

		    System.Boolean isNullOrEmpty2 = System.String.IsNullOrEmpty(_domain) //(String value)

		    if (isNullOrEmpty2 != False)
		        System.String _issuer = this._issuer

		        System.Boolean isNullOrEmpty3 = System.String.IsNullOrEmpty(_issuer) //(String value)

		        if (isNullOrEmpty3 != False)
		            return ""
		        endif
                
		        System.String _environmentId = this._environmentId

		        System.Boolean isNullOrEmpty4 = System.String.IsNullOrEmpty(_environmentId) //(String value)

		        if (isNullOrEmpty4 == False)
                    goto INSN_18348231D
                endif
		        System.String[] local13 = new System.String[6]

		        if ("sip:." == 0)
                    goto INSN_1834821D4
                endif

		        if ("sip:." == 0)
                    goto INSN_18348254A
                endif

		        INSN_1834821D4:
		        local13[0] = "sip:."
		        System.String _issuer2 = this._issuer

		        if (_issuer2 == 0)
                    goto INSN_18348220E
                endif

		        if ("sip:." == 0)
                    goto INSN_18348256A
                endif

		        INSN_18348220E:
		        local13[1] = _issuer2

		        if ("." == 0)
                    goto INSN_183482252
                endif

		        if ("." == 0)
                    goto INSN_18348258A
                endif

		        INSN_183482252:
		        local13[2] = "."
		        System.String _name2 = this._name

		        if (_name2 == 0)
                    goto INSN_18348228C
                endif

		        if ("." == 0)
                    goto INSN_1834825AA
                endif

		        INSN_18348228C:
		        local13[3] = _name2

		        if (".@" == 0)
                    goto INSN_1834822D0
                endif

		        if (".@" == 0)
                    goto INSN_1834825CA
                endif

		        INSN_1834822D0:
		        local13[4] = ".@"
		        System.String _domain2 = this._domain

		        if (_domain2 == 0)
                    goto INSN_18348230A
                endif

		        if (".@" == 0)
                    goto INSN_1834825EA
                endif

		        INSN_18348230A:

		        INSN_18348231D:
		          = new [8]

		        if ("sip:." == 0)
                    goto INSN_18348235E
                endif

		        if ("sip:." == 0)
                    goto INSN_18348260A
                endif

		        INSN_18348235E:
		          = _domain2.

		        if (_name2 == 0)
                    goto INSN_183482398
                endif

		        if ("sip:." == 0)
                    goto INSN_18348262A
                endif

		        INSN_183482398:
		        _name2. = _name2

		        if ("." == 0)
                    goto INSN_1834823DC
                endif
		          = _name2.

		        if ("." == 0)
                    goto INSN_18348264A
                endif

		        INSN_1834823DC:
		          = _domain2.

		        if (_name2 == 0)
                    goto INSN_183482416
                endif

		        if ("." == 0)
                    goto INSN_18348266A
                endif

		        INSN_183482416:
		        _name2. = _name2

		        if ("." == 0)
                    goto INSN_18348245A
                endif
		          = _name2.

		        if ("." == 0)
                    goto INSN_18348268A
                endif

		        INSN_18348245A:
		          = _domain2.

		        if (_name2 == 0)
                    goto INSN_183482494
                endif

		        if ("." == 0)
                    goto INSN_1834826AA
                endif

		        INSN_183482494:
		        _name2. = _name2

		        if (".@" == 0)
                    goto INSN_1834824D8
                endif
		          = _name2.

		        if (".@" == 0)
                    goto INSN_1834826CA
                endif

		        INSN_1834824D8:
		        System.Int32 m_stringLength = _domain2.m_stringLength

		        if (m_stringLength == 0)
                    goto INSN_183482512
                endif

		        if (".@" == 0)
                    goto INSN_1834826EA
                endif

		        INSN_183482512:
		        m_stringLength.m_value = m_stringLength

		        System.String string = System.String.Concat()
		        return string
		        throw new System.NullReferenceException()

		        INSN_18348254A:

		        INSN_18348256A:

		        INSN_18348258A:

		        INSN_1834825AA:

		        INSN_1834825CA:

		        INSN_1834825EA:

		        INSN_18348260A:

		        INSN_18348262A:

		        INSN_18348264A:

		        INSN_18348266A:

		        INSN_18348268A:

		        INSN_1834826AA:

		        INSN_1834826CA:

		        INSN_1834826EA:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AccountId
	System.Boolean IsValidName(System.String name)
		ulong local2 = 0

		System.Char[] charArray = name.ToCharArray()
		System.Int32 length = charArray.Length

		if (local2 < length)
		    System.Char char = charArray[local2]

		    System.String string = .ToString()

		    System.Boolean boolean = .Contains(string) //(String value)

		    if (boolean != False)
		        local2 += 1
		    endif
            
		    ulong local11 = 0
		    return local11
		endif
        
		return True
		throw new System.NullReferenceException()


