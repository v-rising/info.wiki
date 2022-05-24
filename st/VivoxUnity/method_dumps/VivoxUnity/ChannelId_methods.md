Type: ChannelId


	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
	System.String GetUriDesignator(VivoxUnity.ChannelType value)
		System.Int32 local2 = value.value__

		if (local2 != 0)

		    if (local2 != 0)

		        if (local2 == 1)
		            return "e"
		        endif
                
		        return "d"
		    endif
            
		    return "g"
		endif
        

		System.Type type = base.GetType()
		throw new System.NullReferenceException()

		System.String string = System.String.Format()
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
	System.Void .ctor(System.String uri)

		base..ctor()

		[instruction error - managed method being called is null]

		if ("d" == 0)
		    System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex()

		    regex..ctor("sip:confctl-(e|g|d)-([^.]+).([^!|@]+)(?:!p-([^@]+))?@([^@]+)") //(String pattern)

		    System.Text.RegularExpressions.MatchCollection matchCollection = regex.Matches(uri) //(String input)

		    if (matchCollection == 0)
                goto INSN_181966D6C
            endif

		    System.Int32 count = matchCollection.Count

		    if (count != 1)
                goto INSN_181966D6C
            endif
		    ulong local10 = 0

		    System.Text.RegularExpressions.Match item = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups = item.Groups

		    System.Int32 count2 = groups.Count

		    if (count2 != 6)
                goto INSN_181966D6C
            endif
		    ulong local15 = 0

		    System.Text.RegularExpressions.Match item2 = matchCollection.Item

		    System.Text.RegularExpressions.GroupCollection groups2 = item2.Groups
		    System.Int32 1 = 1

		    System.Text.RegularExpressions.Group item3 = groups2.Item

		    System.String value = item3.Value

		    if (value == 0)
                goto INSN_181966CD2
            endif

		    [instruction error - managed method being called is null]

		    if (value != 0)
		    else

		        [instruction error - managed method being called is null]

		        if (value != 0)
		        else

		            [instruction error - managed method being called is null]

		            if (value == 0)
                        goto INSN_181966CD2
                    endif
		        endif
                
		        ulong local25 = 0

		        System.Text.RegularExpressions.Match item4 = matchCollection.Item

		        System.Text.RegularExpressions.GroupCollection groups3 = item4.Groups
		        System.Int32 2 = 2

		        System.Text.RegularExpressions.Group item5 = groups3.Item

		        System.String value2 = item5.Value
		        this._issuer = value2
		        ulong local32 = 0

		        System.Text.RegularExpressions.Match item6 = matchCollection.Item

		        System.Text.RegularExpressions.GroupCollection groups4 = item6.Groups
		        System.Int32 3 = 3

		        System.Text.RegularExpressions.Group item7 = groups4.Item

		        System.String value3 = item7.Value
		        this._name = value3

		        if (this._type != 1)
                    goto INSN_181966C20
                endif
		        ulong local39 = 0

		        System.Text.RegularExpressions.Match item8 = matchCollection.Item

		        System.Text.RegularExpressions.GroupCollection groups5 = item8.Groups
		        System.Int32 4 = 4

		        System.Text.RegularExpressions.Group item9 = groups5.Item

		        System.String value4 = item9.Value
		        VivoxUnity.Channel3DProperties channel3DProperties = new VivoxUnity.Channel3DProperties()

		        channel3DProperties..ctor(value4) //(String properties)
		        this._properties = channel3DProperties

		        INSN_181966C20:
		        ulong local48 = 0

		        VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		        System.String defaultRealm = instance.defaultRealm

		        [instruction error - managed method being called is null]

		        if (instance == 0)
                    goto INSN_181966C92
                endif
		        ulong local52 = 0

		        System.Text.RegularExpressions.Match item10 = matchCollection.Item

		        System.Text.RegularExpressions.GroupCollection groups6 = item10.Groups
		        System.Int32 5 = 5

		        System.Text.RegularExpressions.Group item11 = groups6.Item

		        System.String value5 = item11.Value

		        INSN_181966C92:
		        ulong local59 = 0

		        VivoxUnity.VxClient instance2 = VivoxUnity.VxClient.Instance
		        System.String defaultRealm2 = instance2.defaultRealm
		        this._domain = defaultRealm2
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_181966CD2:

		    System.Type type = .GetType()
		    throw new System.NullReferenceException()

		    System.String string = System.String.Concat()
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
	System.String get_Name()
		System.String _name = this._name
		return _name



	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
	VivoxUnity.ChannelType get_Type()
		VivoxUnity.ChannelType _type = this._type
		return _type



	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
	System.Boolean Equals(System.Object obj)

		System.Type type = base.GetType()

		System.Type type2 = obj.GetType()

		System.Boolean boolean = System.Type.op_Inequality(type, type2) //(Type left, Type right)

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local8 = 0

		    if (obj == 0)
                goto INSN_181965DC2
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

		            if (local8 != 0)
		                  = obj.
		                System.Boolean local16 = this._type == local8
		                return local16
		            endif
                    
		            ulong local17 = 0
		            return local17

		            INSN_181965DC2:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
	System.Boolean Equals(VivoxUnity.ChannelId other)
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

		        if (boolean3 != False)
		            VivoxUnity.ChannelType _type = other._type
		            System.Boolean local15 = this._type == _type
		            return local15
		        endif
                
		        ulong local16 = 0
		        return local16
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
	System.Int32 GetHashCode()
		ulong local1 = 0
		System.String _domain = this._domain

		if (_domain != 0)

		    System.Int32 hashCode = _domain.GetHashCode()
		else
		endif
        
		System.String _name = this._name

		if (_name == 0)
            goto INSN_181965E2B
        endif

		System.Int32 hashCode2 = _name.GetHashCode()

		INSN_181965E2B:
		System.String _issuer = this._issuer
		System.Int64 local7 = local1 * 397

		if (_issuer == 0)
            goto INSN_181965E51
        endif

		System.Int32 hashCode3 = _issuer.GetHashCode()

		INSN_181965E51:
		System.String _domain2 = this._domain
		System.Int64 local10 = local7 * 397

		if (_domain2 == 0)
            goto INSN_181965E77
        endif

		System.Int32 hashCode4 = _domain2.GetHashCode()

		INSN_181965E77:

		[instruction error - managed method being called is null]
		System.Int64 local13 = local10 * 397
		System.Int64 local14 = local13 * 397
		return hashCode4



	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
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

	Declaring Type: VivoxUnity.ChannelId
	static System.Boolean IsNullOrEmpty(VivoxUnity.ChannelId id)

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

	Declaring Type: VivoxUnity.ChannelId
	System.String ToString()

		System.Boolean isValid = this.IsValid()

		if (isValid != False)

		    if (this._type == 1)
		        VivoxUnity.Channel3DProperties _properties = this._properties

		        System.String string = _properties.ToString()
		    else
		        System.String empty = System.String.Empty
		    endif
            
		    System.Int64 local6 = 10
		    System.String[] local7 = new System.String[10]

		    if ("sip:confctl-" == 0)
                goto INSN_1819663FA
            endif

		    if ("sip:confctl-" == 0)
                goto INSN_1819666C7
            endif

		    INSN_1819663FA:
		    local7[0] = "sip:confctl-"
		    VivoxUnity.ChannelType _type = this._type
		    System.Int32 local9 = _type.value__

		    if (_type == 0)
                goto INSN_181966475
            endif

		    if (_type == 0)
                goto INSN_18196646C
            endif

		    if (local9 != 1)
                goto INSN_1819666E7
            endif

		    INSN_18196646C:

		    INSN_181966475:

		    if ("g" == 0)
                goto INSN_181966499
            endif

		    if ("d" == 0)
                goto INSN_181966789
            endif

		    INSN_181966499:
		    local7[1] = "g"

		    if ("-" == 0)
                goto INSN_1819664DD
            endif

		    if ("-" == 0)
                goto INSN_1819667A9
            endif

		    INSN_1819664DD:
		    local7[2] = "-"
		    System.String _issuer = this._issuer

		    if (_issuer == 0)
                goto INSN_181966517
            endif

		    if ("-" == 0)
                goto INSN_1819667C9
            endif

		    INSN_181966517:
		    local7[3] = _issuer

		    if ("." == 0)
                goto INSN_18196655B
            endif

		    if ("." == 0)
                goto INSN_1819667E9
            endif

		    INSN_18196655B:
		    local7[4] = "."
		    System.String _name = this._name

		    if (_name == 0)
                goto INSN_181966595
            endif

		    if ("." == 0)
                goto INSN_181966809
            endif

		    INSN_181966595:
		    local7[5] = _name
		    System.String _environmentId = this._environmentId

		    if (_environmentId == 0)
                goto INSN_1819665CF
            endif

		    if ("." == 0)
                goto INSN_181966829
            endif

		    INSN_1819665CF:
		    local7[6] = _environmentId

		    if (empty == 0)
                goto INSN_181966605
            endif

		    if ("." == 0)
                goto INSN_181966849
            endif

		    INSN_181966605:
		    local7[7] = empty

		    if ("@" == 0)
                goto INSN_181966649
            endif

		    if ("@" == 0)
                goto INSN_181966869
            endif

		    INSN_181966649:
		    local7[8] = "@"
		    System.String _domain = this._domain

		    if (_domain == 0)
                goto INSN_181966683
            endif

		    if ("@" == 0)
                goto INSN_181966889
            endif

		    INSN_181966683:
		    local7[9] = _domain

		    System.String string2 = System.String.Concat(local7) //(String[] values)
		    return string2
		endif
        
		return ""

		INSN_1819666C7:

		INSN_1819666E7:

		System.Type type = base.GetType()
		throw new System.NullReferenceException()

		System.String string3 = System.String.Format()
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string3) //(String message)

		INSN_181966789:

		INSN_1819667A9:

		INSN_1819667C9:

		INSN_1819667E9:

		INSN_181966809:

		INSN_181966829:

		INSN_181966849:

		INSN_181966869:

		INSN_181966889:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
	System.Boolean IsValid()
		System.String _name = this._name

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_name) //(String value)

		if (isNullOrEmpty != False)
		    System.String _domain = this._domain

		    System.Boolean isNullOrEmpty2 = System.String.IsNullOrEmpty(_domain) //(String value)

		    if (isNullOrEmpty2 != False)
		        System.String _issuer = this._issuer

		        System.Boolean isNullOrEmpty3 = System.String.IsNullOrEmpty(_issuer) //(String value)

		        if (isNullOrEmpty3 != False)
                    goto INSN_1819662BE
                endif
		    endif
            
		    System.String _name2 = this._name
		    ulong local11 = 0

		    System.Char[] charArray = _name2.ToCharArray()
		    System.Int32 length = charArray.Length

		    if (local11 >= length)
                goto INSN_1819661A9
            endif
		    System.Char char = charArray[local11]

		    System.String string = .ToString()

		    System.Boolean boolean = .Contains(string) //(String value)

		    if (boolean == False)
                goto INSN_1819662BE
            endif
		    local11 += 1

		    INSN_1819661A9:

		    if (this._type != 1)
                goto INSN_1819662AC
            endif
		    VivoxUnity.Channel3DProperties _properties = this._properties
		    System.Int32 _audibleDistance = _properties._audibleDistance

		    if (_audibleDistance <= 0)
                goto INSN_1819662BE
            endif
		    System.Int32 _conversationalDistance = _properties._conversationalDistance
		    System.Single _audioFadeIntensityByDistance = _properties._audioFadeIntensityByDistance
		    ulong local24 = 0

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'AudioFadeModel' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    VivoxUnity.AudioFadeModel _audioFadeModel = _properties._audioFadeModel

		    System.Boolean isDefined = System.Enum.IsDefined(typeFromHandle, typeFromHandle) //(Type enumType, Object value)

		    if (isDefined == False)
                goto INSN_1819662BE
            endif

		    INSN_1819662AC:
		    return True

		    INSN_1819662BE:
		    ulong local30 = 0
		    return local30
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.ChannelId
	System.Boolean IsValidName(System.String name)
		ulong local2 = 0

		System.Char[] charArray = name.ToCharArray()
		System.Int32 length = charArray.Length

		if (local2 < length)
		    System.Char char = charArray[local2]

		    System.String string = .ToString()

		    System.Boolean boolean = .Contains(string) //(String value)

		    if (boolean == False)
                goto INSN_181966094
            endif
		    local2 += 1
		endif
        
		return True

		INSN_181966094:
		ulong local11 = 0
		return local11
		throw new System.NullReferenceException()


