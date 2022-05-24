Type: Channel3DProperties


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Channel3DProperties
	System.Void .ctor()

		base..ctor()
		this._audibleDistance = 32
		this._conversationalDistance = 1
		this._audioFadeIntensityByDistance = 1
		this._audioFadeModel = 1
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Channel3DProperties
	System.Void .ctor(System.String properties)

		base..ctor()
		System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex()

		regex..ctor("([^-]+)-([^-]+)-([^-]+)-([^-]+)") //(String pattern)

		System.Text.RegularExpressions.MatchCollection matchCollection = regex.Matches(properties) //(String input)
		ulong local7 = 0

		System.Text.RegularExpressions.Match item = matchCollection.Item

		System.Text.RegularExpressions.GroupCollection groups = item.Groups
		System.Int32 1 = 1

		System.Text.RegularExpressions.Group item2 = groups.Item

		System.String value = item2.Value

		System.Int32 int32 = System.Int32.Parse(value) //(String s)
		this._audibleDistance = int32
		ulong local16 = 0

		System.Text.RegularExpressions.Match item3 = matchCollection.Item

		System.Text.RegularExpressions.GroupCollection groups2 = item3.Groups
		System.Int32 2 = 2

		System.Text.RegularExpressions.Group item4 = groups2.Item

		System.String value2 = item4.Value

		System.Int32 int322 = System.Int32.Parse(value2) //(String s)
		this._conversationalDistance = int322
		ulong local25 = 0

		System.Text.RegularExpressions.Match item5 = matchCollection.Item

		System.Text.RegularExpressions.GroupCollection groups3 = item5.Groups
		System.Int32 3 = 3

		System.Text.RegularExpressions.Group item6 = groups3.Item

		System.String value3 = item6.Value
		System.Globalization.CultureInfo cultureInfo = new System.Globalization.CultureInfo()

		cultureInfo..ctor("en-US") //(String name)

		System.Single single = System.Single.Parse(value3, cultureInfo) //(String s, IFormatProvider provider)
		this._audioFadeIntensityByDistance = single
		ulong local36 = 0

		System.Text.RegularExpressions.Match item7 = matchCollection.Item

		System.Text.RegularExpressions.GroupCollection groups4 = item7.Groups
		System.Int32 4 = 4

		System.Text.RegularExpressions.Group item8 = groups4.Item

		System.String value4 = item8.Value

		System.Int32 int323 = System.Int32.Parse(value4) //(String s)
		this._audioFadeModel = int323
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Channel3DProperties
	System.Void .ctor(System.Int32 audibleDistance, System.Int32 conversationalDistance, System.Single audioFadeIntensityByDistanceaudio, VivoxUnity.AudioFadeModel audioFadeModel)

		base..ctor()
		this._audioFadeIntensityByDistance = audioFadeIntensityByDistanceaudio
		this._audibleDistance = audibleDistance
		this._audioFadeModel = 0
		this._conversationalDistance = conversationalDistance
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Channel3DProperties
	System.Boolean IsValid()
		System.Int32 _audibleDistance = this._audibleDistance

		if (_audibleDistance > 0)
		    System.Int32 _conversationalDistance = this._conversationalDistance
		    System.Single _audioFadeIntensityByDistance = this._audioFadeIntensityByDistance
		    ulong local4 = 0

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'AudioFadeModel' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    VivoxUnity.AudioFadeModel _audioFadeModel = this._audioFadeModel

		    System.Boolean isDefined = System.Enum.IsDefined(typeFromHandle, typeFromHandle) //(Type enumType, Object value)
		    return isDefined
		endif
        
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Channel3DProperties
	System.String ToString()
		ulong local1 = 0
		System.Object[] local2 = new System.Object[4]
		System.Int32 _audibleDistance = this._audibleDistance

		if (local2 != 0)

		    if (local2 == 0)
                goto INSN_183487288
            endif
		endif
        
		local2[0] = local2
		System.Int32 _conversationalDistance = this._conversationalDistance

		if (_conversationalDistance == 0)
            goto INSN_183487182
        endif

		if (_conversationalDistance == 0)
            goto INSN_1834872A8
        endif

		INSN_183487182:
		local2[1] = _conversationalDistance
		System.Single _audioFadeIntensityByDistance = this._audioFadeIntensityByDistance
		System.Globalization.CultureInfo cultureInfo = new System.Globalization.CultureInfo()

		cultureInfo..ctor("en-US") //(String name)

		System.String string = .ToString("0.000", cultureInfo) //(String format, IFormatProvider provider)

		if (string == 0)
            goto INSN_1834871FE
        endif

		if (string == 0)
            goto INSN_1834872C8
        endif

		INSN_1834871FE:
		local2[2] = string
		VivoxUnity.AudioFadeModel _audioFadeModel = this._audioFadeModel

		if (_audioFadeModel == 0)
            goto INSN_18348724F
        endif

		if (_audioFadeModel == 0)
            goto INSN_1834872E8
        endif

		INSN_18348724F:
		local2[3] = _audioFadeModel

		System.String string2 = System.String.Format("!p-{0}-{1}-{2}-{3}", local2) //(String format, Object[] args)
		return string2
		throw new System.NullReferenceException()

		INSN_183487288:

		INSN_1834872A8:

		INSN_1834872C8:

		INSN_1834872E8:


