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
                goto INSN_181961CC2
            endif

		    System.Int32 count = matchCollection.Count

		    if (count != 1)
                goto INSN_181961CC2
            endif
		    ulong local12 = 0

		    System.Text.RegularExpressions.Match item = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups = item.Groups

		    System.Int32 count2 = groups.Count

		    if (count2 != 4)
                goto INSN_181961CC2
            endif
		    ulong local17 = 0

		    System.Text.RegularExpressions.Match item2 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups2 = item2.Groups

		    System.Text.RegularExpressions.Group item3 = groups2.Item

		    System.String value = item3.Value

		    [instruction error - managed method being called is null]

		    if (value != 0)
                goto INSN_181961C2C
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
                goto INSN_181961BD1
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
                goto INSN_1819619E3
            endif
		    ulong local73 = 0

		    System.Text.RegularExpressions.Match item14 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups8 = item14.Groups
		    System.Int32 3 = 3

		    System.Text.RegularExpressions.Group item15 = groups8.Item

		    System.String value7 = item15.Value

		    INSN_1819619E3:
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
                goto INSN_181961422
            endif

		    [instruction error - managed method being called is null]

		    if ("." != 0)
                goto INSN_1819613D9
            endif

		    [instruction error - managed method being called is null]

		    if ("." == 0)

		        System.String string = .Replace("-", "") //(String oldValue, String newValue)
		        this._environmentId = string
		    endif
            
		    System.Int32 4 = 4

		    System.Int32 int32 = domain.IndexOf(".", 4) //(String value, StringComparison comparisonType)

		    if (int32 <= 0)
                goto INSN_181961348
            endif

		    System.Boolean isValidName = this.IsValidName(name) //(String name)

		    if (isValidName == False)
                goto INSN_1819612BA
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
                goto INSN_181960F6A
            endif
		    ulong local23 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.Byte[] bytes = uTF8.GetBytes()

		    INSN_181960F6A:

		    if (constant49 == 0)
                goto INSN_181960FFF
            endif

		    if (local7 >= bytes)
                goto INSN_181960FF7
            endif

		    System.String string3 = local7.Replace(" ", "") //(String oldValue, String newValue)

		    if (string3 == 0)
                goto INSN_181960FDA
            endif

		    if (string3 == 0)
                goto INSN_1819611DF
            endif

		    INSN_181960FDA:
		    local7 += 1

		    INSN_181960FF7:

		    INSN_181960FFF:
		    this._issuer = issuer
		    this._name = name
		    ulong local28 = 0

		    VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		    System.String defaultRealm = instance.defaultRealm

		    [instruction error - managed method being called is null]

		    if (instance != 0)
                goto INSN_181961050
            endif
		    ulong local32 = 0

		    VivoxUnity.VxClient instance2 = VivoxUnity.VxClient.Instance
		    System.String defaultRealm2 = instance2.defaultRealm

		    INSN_181961050:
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
                    goto INSN_181961F4B
                endif
		        System.String[] local13 = new System.String[5]

		        if ("." == 0)
                    goto INSN_181961E3C
                endif

		        if ("." == 0)
                    goto INSN_18196213E
                endif

		        INSN_181961E3C:
		        local13[0] = "."
		        System.String _issuer2 = this._issuer

		        if (_issuer2 == 0)
                    goto INSN_181961E76
                endif

		        if ("." == 0)
                    goto INSN_18196215E
                endif

		        INSN_181961E76:
		        local13[1] = _issuer2

		        if ("." == 0)
                    goto INSN_181961EBA
                endif

		        if ("." == 0)
                    goto INSN_18196217E
                endif

		        INSN_181961EBA:
		        local13[2] = "."
		        System.String _name2 = this._name

		        if (_name2 == 0)
                    goto INSN_181961EF4
                endif

		        if ("." == 0)
                    goto INSN_18196219E
                endif

		        INSN_181961EF4:
		        local13[3] = _name2

		        if ("." == 0)
                    goto INSN_181961F38
                endif

		        if ("." == 0)
                    goto INSN_1819621BE
                endif

		        INSN_181961F38:

		        INSN_181961F4B:
		          = new [7]

		        if ("." == 0)
                    goto INSN_181961F8C
                endif

		        if ("." == 0)
                    goto INSN_1819621DE
                endif

		        INSN_181961F8C:
		          = _name2.

		        if (_issuer2 == 0)
                    goto INSN_181961FC6
                endif

		        if ("." == 0)
                    goto INSN_1819621FE
                endif

		        INSN_181961FC6:
		        _issuer2. = _issuer2

		        if ("." == 0)
                    goto INSN_18196200A
                endif
		          = _issuer2.

		        if ("." == 0)
                    goto INSN_18196221E
                endif

		        INSN_18196200A:
		          = _name2.

		        if (_issuer2 == 0)
                    goto INSN_181962044
                endif

		        if ("." == 0)
                    goto INSN_18196223E
                endif

		        INSN_181962044:
		        _issuer2. = _issuer2

		        if ("." == 0)
                    goto INSN_181962088
                endif
		          = _issuer2.

		        if ("." == 0)
                    goto INSN_18196225E
                endif

		        INSN_181962088:
		          = _name2.

		        if (_name2 == 0)
                    goto INSN_1819620C2
                endif

		        if ("." == 0)
                    goto INSN_18196227E
                endif

		        INSN_1819620C2:
		        _name2. = _name2

		        if ("." == 0)
                    goto INSN_181962106
                endif
		          = _name2.

		        if ("." == 0)
                    goto INSN_18196229E
                endif

		        INSN_181962106:

		        System.String string = System.String.Concat()
		        return string
		        throw new System.NullReferenceException()

		        INSN_18196213E:

		        INSN_18196215E:

		        INSN_18196217E:

		        INSN_18196219E:

		        INSN_1819621BE:

		        INSN_1819621DE:

		        INSN_1819621FE:

		        INSN_18196221E:

		        INSN_18196223E:

		        INSN_18196225E:

		        INSN_18196227E:

		        INSN_18196229E:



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
                goto INSN_181960464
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

		        INSN_181960464:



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
            goto INSN_181960535
        endif

		System.Int32 hashCode2 = _name.GetHashCode()

		INSN_181960535:
		System.String _issuer = this._issuer
		System.Int64 local7 = local1 * 397

		if (_issuer == 0)
            goto INSN_181960558
        endif

		System.Int32 hashCode3 = _issuer.GetHashCode()

		INSN_181960558:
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
            goto INSN_1819605C4
        endif
		System.String _domain = id._domain

		System.Boolean isNullOrEmpty2 = System.String.IsNullOrEmpty(_domain) //(String value)

		if (isNullOrEmpty2 == False)
            goto INSN_1819605C4
        endif
		System.String _issuer = id._issuer

		System.Boolean isNullOrEmpty3 = System.String.IsNullOrEmpty(_issuer) //(String value)
		return isNullOrEmpty3

		INSN_1819605C4:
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
                    goto INSN_1819608DD
                endif
		        System.String[] local13 = new System.String[6]

		        if ("sip:." == 0)
                    goto INSN_181960794
                endif

		        if ("sip:." == 0)
                    goto INSN_181960B0A
                endif

		        INSN_181960794:
		        local13[0] = "sip:."
		        System.String _issuer2 = this._issuer

		        if (_issuer2 == 0)
                    goto INSN_1819607CE
                endif

		        if ("sip:." == 0)
                    goto INSN_181960B2A
                endif

		        INSN_1819607CE:
		        local13[1] = _issuer2

		        if ("." == 0)
                    goto INSN_181960812
                endif

		        if ("." == 0)
                    goto INSN_181960B4A
                endif

		        INSN_181960812:
		        local13[2] = "."
		        System.String _name2 = this._name

		        if (_name2 == 0)
                    goto INSN_18196084C
                endif

		        if ("." == 0)
                    goto INSN_181960B6A
                endif

		        INSN_18196084C:
		        local13[3] = _name2

		        if (".@" == 0)
                    goto INSN_181960890
                endif

		        if (".@" == 0)
                    goto INSN_181960B8A
                endif

		        INSN_181960890:
		        local13[4] = ".@"
		        System.String _domain2 = this._domain

		        if (_domain2 == 0)
                    goto INSN_1819608CA
                endif

		        if (".@" == 0)
                    goto INSN_181960BAA
                endif

		        INSN_1819608CA:

		        INSN_1819608DD:
		          = new [8]

		        if ("sip:." == 0)
                    goto INSN_18196091E
                endif

		        if ("sip:." == 0)
                    goto INSN_181960BCA
                endif

		        INSN_18196091E:
		          = _domain2.

		        if (_name2 == 0)
                    goto INSN_181960958
                endif

		        if ("sip:." == 0)
                    goto INSN_181960BEA
                endif

		        INSN_181960958:
		        _name2. = _name2

		        if ("." == 0)
                    goto INSN_18196099C
                endif
		          = _name2.

		        if ("." == 0)
                    goto INSN_181960C0A
                endif

		        INSN_18196099C:
		          = _domain2.

		        if (_name2 == 0)
                    goto INSN_1819609D6
                endif

		        if ("." == 0)
                    goto INSN_181960C2A
                endif

		        INSN_1819609D6:
		        _name2. = _name2

		        if ("." == 0)
                    goto INSN_181960A1A
                endif
		          = _name2.

		        if ("." == 0)
                    goto INSN_181960C4A
                endif

		        INSN_181960A1A:
		          = _domain2.

		        if (_name2 == 0)
                    goto INSN_181960A54
                endif

		        if ("." == 0)
                    goto INSN_181960C6A
                endif

		        INSN_181960A54:
		        _name2. = _name2

		        if (".@" == 0)
                    goto INSN_181960A98
                endif
		          = _name2.

		        if (".@" == 0)
                    goto INSN_181960C8A
                endif

		        INSN_181960A98:
		        System.Int32 m_stringLength = _domain2.m_stringLength

		        if (m_stringLength == 0)
                    goto INSN_181960AD2
                endif

		        if (".@" == 0)
                    goto INSN_181960CAA
                endif

		        INSN_181960AD2:
		        m_stringLength.m_value = m_stringLength

		        System.String string = System.String.Concat()
		        return string
		        throw new System.NullReferenceException()

		        INSN_181960B0A:

		        INSN_181960B2A:

		        INSN_181960B4A:

		        INSN_181960B6A:

		        INSN_181960B8A:

		        INSN_181960BAA:

		        INSN_181960BCA:

		        INSN_181960BEA:

		        INSN_181960C0A:

		        INSN_181960C2A:

		        INSN_181960C4A:

		        INSN_181960C6A:

		        INSN_181960C8A:

		        INSN_181960CAA:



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


