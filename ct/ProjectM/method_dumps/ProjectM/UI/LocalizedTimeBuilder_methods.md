Type: LocalizedTimeBuilder


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizedTimeBuilder
	System.Void _ValidateTimeValueLength(System.Int32 length)
		System.Collections.Generic.List`1<StunLocalization.LocalizedString> _TimeValueStrings = this._TimeValueStrings

		while ( < length)
		    ulong local3 = 0

		    _TimeValueStrings.Add(local3) //(T item)
		    System.Collections.Generic.List`1<StunLocalization.LocalizedString> _TimeValueStrings2 = this._TimeValueStrings
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizedTimeBuilder
	StunLocalization.LocalizedString BuildTimeString(System.Single timeLeft, ProjectM.UI.TimeLocalizationKeys& keys, ProjectM.UI.TimeValueSeperator seperator)
		ulong local4 = 0

		if ( == local4)
		    System.Collections.Generic.List`1<StunLocalization.LocalizedString> list = new System.Collections.Generic.List`1<StunLocalization.LocalizedString>()

		    list..ctor()
		endif
        
		System.Single local6 =  / 3600
		ulong local8 = 0
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 1 = 1

		._ValidateTimeValueLength(1) //(Int32 length)

		if ( > local9)
            goto INSN_182EF2E11
        endif
		ulong local12 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182EF2E11:
		  = local4.
		  = local4.

		if ( != 2)
            goto INSN_182EF2E68
        endif

		INSN_182EF2E68:
		  = seperator.
		StunLocalization.LocalizedKeyValue[] local13 = new StunLocalization.LocalizedKeyValue[1]

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local13[0] = constant44
		local13[0] = local17
		local13[0] = local18
		System.Type _ValueType = localizedKeyValue._ValueType
		local13[0] = _ValueType

		System.Boolean boolean = .Set()
		ulong local22 = 0

		.set_Item(local22, local8) //(Int32 index, T value)

		if ( == 2)
            goto INSN_182EF2FFC
        endif

		._ValidateTimeValueLength(boolean) //(Int32 length)
		ulong local24 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		if ( != 2)
            goto INSN_182EF3089
        endif

		INSN_182EF2FFC:

		if ( > 0)
            goto INSN_182EF3016
        endif
		ulong local25 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182EF3016:
		this._TimeString = local8
		this. = _ValueType
		return this

		INSN_182EF3089:

		if ( == 4)
            goto INSN_182EF30A0
        endif

		if ( != 0)
            goto INSN_182EF30A0
        endif

		INSN_182EF30A0:
		  = seperator.
		StunLocalization.LocalizedKeyValue[] local26 = new StunLocalization.LocalizedKeyValue[1]

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		localizedKeyValue2.FloatValue.Format = constant73
		System.String format = localizedKeyValue2.IntValue.Format
		localizedKeyValue2.FloatValue.Format = format
		System.String format2 = localizedKeyValue2.FloatValue.Format
		localizedKeyValue2.FloatValue.Format = format2
		System.Type _ValueType2 = localizedKeyValue2._ValueType
		localizedKeyValue2.FloatValue.Format = _ValueType2

		System.Boolean boolean2 = .Set()

		.set_Item()

		if (constant64 == 2)
            goto INSN_182EF323F
        endif
		ulong local35 = 0

		if (local10 <= local35)
            goto INSN_182EF330D
        endif

		._ValidateTimeValueLength(boolean2) //(Int32 length)
		ulong local37 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = seperator.
		StunLocalization.LocalizedKeyValue[] local38 = new StunLocalization.LocalizedKeyValue[1]

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()

		INSN_182EF323F:
		ulong local41 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		this._TimeString = local35
		local38[0] = constant89
		local38[0] = local43
		System.String format3 = localizedKeyValue3.FloatValue.Format
		local38[0] = format3
		System.Type _ValueType3 = localizedKeyValue3._ValueType
		local38[0] = _ValueType3

		System.Boolean boolean3 = .Set()

		.set_Item()

		if ( == 2)
            goto INSN_182EF323F
        endif

		INSN_182EF330D:
		  = boolean3.

		.RemoveAt()

		if (local38 >= 1)
            goto INSN_182EF3330
        endif

		if (boolean3 == True)
            goto INSN_182EF3843
        endif

		if (boolean3 != False)
            goto INSN_182EF3D90
        endif

		if (boolean3 == True)
            goto INSN_182EF361A
        endif

		if (boolean3 == True)
            goto INSN_182EF349C
        endif

		if (boolean3 != True)
            goto INSN_182EF387C
        endif
		StunLocalization.LocalizedKeyValue[] local48 = new StunLocalization.LocalizedKeyValue[boolean3]
		ulong local49 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local49.
		  = local49.

		.RemoveAt(format3, "value0") //(Int32 )
		local48[0] = constant116
		local48[0] = _ValueType3
		StunLocalization.LocalizedKeyValue local52 = local48[0]
		local48[0] = local52
		StunLocalization.LocalizedKeyValue local53 = local48[2]
		local48[0] = local53

		if ( > 1)
            goto INSN_182EF345D
        endif
		ulong local54 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182EF345D:
		StunLocalization.LocalizedKeyValue local56 = local48[7]
		StunLocalization.LocalizedKeyValue local57 = local48[5]

		StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create(format3, "value1") //(String key, String value)

		INSN_182EF349C:
		  = seperator.
		StunLocalization.LocalizedKeyValue[] local59 = new StunLocalization.LocalizedKeyValue[3]
		ulong local60 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local60.
		  = local60.

		StunLocalization.LocalizedKeyValue localizedKeyValue5 = StunLocalization.LocalizedKeyValue.Create(format3, "value0") //(String key, String value)
		local59[0] = constant132
		local59[0] = local64
		System.String format4 = localizedKeyValue5.FloatValue.Format
		local59[0] = format4
		local59[0] = local66
		ulong local67 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = localizedKeyValue5.
		  = localizedKeyValue5.

		StunLocalization.LocalizedKeyValue localizedKeyValue6 = StunLocalization.LocalizedKeyValue.Create(format3, "value1") //(String key, String value)
		local59[8] = constant140
		local59[8] = local71
		System.String format5 = localizedKeyValue6.FloatValue.Format
		local59[8] = format5
		local59[8] = local73

		if ( > 2)
            goto INSN_182EF35D5
        endif
		ulong local74 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182EF35D5:
		  = localizedKeyValue6.
		  = localizedKeyValue6.

		StunLocalization.LocalizedKeyValue localizedKeyValue7 = StunLocalization.LocalizedKeyValue.Create(format3, "value2") //(String key, String value)

		INSN_182EF361A:
		  = seperator.
		StunLocalization.LocalizedKeyValue[] local77 = new StunLocalization.LocalizedKeyValue[4]
		ulong local78 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local78.
		  = local78.

		StunLocalization.LocalizedKeyValue localizedKeyValue8 = StunLocalization.LocalizedKeyValue.Create(format3, "value0") //(String key, String value)
		local77[0] = constant156
		local77[0] = local82
		System.String format6 = localizedKeyValue8.FloatValue.Format
		local77[0] = format6
		local77[0] = local84
		ulong local85 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = localizedKeyValue8.
		  = localizedKeyValue8.

		StunLocalization.LocalizedKeyValue localizedKeyValue9 = StunLocalization.LocalizedKeyValue.Create(format3, "value1") //(String key, String value)
		local77[8] = constant164
		local77[8] = local89
		System.String format7 = localizedKeyValue9.FloatValue.Format
		local77[8] = format7
		local77[8] = local91
		ulong local92 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = localizedKeyValue9.
		  = localizedKeyValue9.

		StunLocalization.LocalizedKeyValue localizedKeyValue10 = StunLocalization.LocalizedKeyValue.Create(format3, "value2") //(String key, String value)
		local77[16] = constant172
		local77[16] = local96
		System.String format8 = localizedKeyValue10.FloatValue.Format
		local77[16] = format8
		local77[16] = local98

		if ( > 3)
            goto INSN_182EF37DA
        endif
		ulong local99 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182EF37DA:
		  = localizedKeyValue10.
		  = localizedKeyValue10.

		StunLocalization.LocalizedKeyValue localizedKeyValue11 = StunLocalization.LocalizedKeyValue.Create(format3, "value2") //(String key, String value)

		StunLocalization.LocalizedString[] localizedStringArray = .ToArray()

		INSN_182EF3843:

		if (localizedStringArray == 4)
            goto INSN_182EF3B11
        endif

		if (localizedStringArray == 3)
            goto INSN_182EF398C
        endif

		if (localizedStringArray == 2)
            goto INSN_182EF388E
        endif

		INSN_182EF387C:

		if (localizedStringArray != 1)
            goto INSN_182EF3D90
        endif

		INSN_182EF388E:
		  = seperator.
		StunLocalization.LocalizedKeyValue[] local103 = new StunLocalization.LocalizedKeyValue[2]
		ulong local104 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local104.
		  = local104.

		StunLocalization.LocalizedKeyValue localizedKeyValue12 = StunLocalization.LocalizedKeyValue.Create(format3, "value0") //(String key, String value)
		local103[0] = constant198
		local103[0] = local108
		System.String format9 = localizedKeyValue12.FloatValue.Format
		local103[0] = format9
		local103[0] = local110

		if ( > 1)
            goto INSN_182EF3949
        endif
		ulong local111 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182EF3949:
		  = localizedKeyValue12.
		  = localizedKeyValue12.

		StunLocalization.LocalizedKeyValue localizedKeyValue13 = StunLocalization.LocalizedKeyValue.Create(format3, "value1") //(String key, String value)

		INSN_182EF398C:
		  = seperator.
		StunLocalization.LocalizedKeyValue[] local114 = new StunLocalization.LocalizedKeyValue[3]
		ulong local115 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local115.
		  = local115.

		StunLocalization.LocalizedKeyValue localizedKeyValue14 = StunLocalization.LocalizedKeyValue.Create(format3, "value0") //(String key, String value)
		local114[0] = constant215
		local114[0] = local119
		System.String format10 = localizedKeyValue14.FloatValue.Format
		local114[0] = format10
		local114[0] = local121
		ulong local122 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = localizedKeyValue14.
		  = localizedKeyValue14.

		StunLocalization.LocalizedKeyValue localizedKeyValue15 = StunLocalization.LocalizedKeyValue.Create(format3, "value1") //(String key, String value)
		local114[8] = constant223
		local114[8] = local126
		System.String format11 = localizedKeyValue15.FloatValue.Format
		local114[8] = format11
		local114[8] = local128

		if ( > 2)
            goto INSN_182EF3AC5
        endif
		ulong local129 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182EF3AC5:
		  = localizedKeyValue15.
		  = localizedKeyValue15.

		StunLocalization.LocalizedKeyValue localizedKeyValue16 = StunLocalization.LocalizedKeyValue.Create(format3, "value2") //(String key, String value)

		INSN_182EF3B11:
		  = seperator.
		StunLocalization.LocalizedKeyValue[] local132 = new StunLocalization.LocalizedKeyValue[4]
		ulong local133 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = local133.
		  = local133.

		StunLocalization.LocalizedKeyValue localizedKeyValue17 = StunLocalization.LocalizedKeyValue.Create(format3, "value0") //(String key, String value)
		local132[0] = constant240
		local132[0] = local137
		System.String format12 = localizedKeyValue17.FloatValue.Format
		local132[0] = format12
		local132[0] = local139
		ulong local140 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = localizedKeyValue17.
		  = localizedKeyValue17.

		StunLocalization.LocalizedKeyValue localizedKeyValue18 = StunLocalization.LocalizedKeyValue.Create(format3, "value1") //(String key, String value)
		local132[8] = constant248
		local132[8] = local144
		System.String format13 = localizedKeyValue18.FloatValue.Format
		local132[8] = format13
		local132[8] = local146
		ulong local147 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		  = localizedKeyValue18.
		  = localizedKeyValue18.

		StunLocalization.LocalizedKeyValue localizedKeyValue19 = StunLocalization.LocalizedKeyValue.Create(format3, "value2") //(String key, String value)
		local132[16] = constant256
		local132[16] = local151
		System.String format14 = localizedKeyValue19.FloatValue.Format
		local132[16] = format14
		local132[16] = local153

		if ( > 3)
            goto INSN_182EF3CD1
        endif
		ulong local154 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		INSN_182EF3CD1:
		  = localizedKeyValue19.
		  = localizedKeyValue19.

		StunLocalization.LocalizedKeyValue localizedKeyValue20 = StunLocalization.LocalizedKeyValue.Create(format3, "value2") //(String key, String value)
		local132[24] = constant264
		local132[24] = local158
		System.String format15 = localizedKeyValue20.FloatValue.Format
		local132[24] = format15
		local132[24] = local160

		System.Boolean boolean4 = .Set()

		StunLocalization.LocalizedString[] localizedStringArray2 = .ToArray()

		System.String string = System.String.Join<StunLocalization.LocalizedString>(", ", localizedStringArray2) //(String separator, IEnumerable`1 values)

		.ForceSet(string) //(String text)

		INSN_182EF3D90:
		this._TimeString = format15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizedTimeBuilder
	System.String GetTimeString(ProjectM.UI.TimeLocalizationKeys& keys, ProjectM.UI.TimeType type, System.Int32 value)
		System.Int32 local5 = type.value__

		StunLocalization.LocalizedString localizedTimeString = .GetLocalizedTimeString()
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.LocalizedTimeBuilder
	StunLocalization.LocalizedString GetLocalizedTimeString(ProjectM.UI.TimeLocalizationKeys& keys, ProjectM.UI.TimeType type, System.Int32 value)

		if (value != 0)

		    if (value != 0)

		        if (value != 0)

		            if (value != 1)
		                ulong local4 = 0
		                this._TimeString = local4
		                this. = local4
		                return this
		            endif
                    
		            System.Int64 local5 = 1
		              = type.
		            StunLocalization.LocalizedKeyValue[] local6 = new StunLocalization.LocalizedKeyValue[1]

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		            local6[0] = constant15
		            local6[0] = local10
		            System.String format = localizedKeyValue.FloatValue.Format
		            local6[0] = format
		            System.Type _ValueType = localizedKeyValue._ValueType
		            local6[0] = _ValueType

		            System.Boolean boolean = .Set()
		              = keys.
		              = keys.
		            this._TimeString = format
		            this. = _ValueType
		        endif
                
		        System.Int64 local15 = 1
		          = type.
		        StunLocalization.LocalizedKeyValue[] local16 = new StunLocalization.LocalizedKeyValue[1]

		        StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		        local16[0] = constant24
		        local16[0] = local20
		        local16[0] = local21
		        local16[0] = local22

		        System.Boolean boolean2 = .Set()
		        StunLocalization.LocalizationKey minuteShortKey = keys.MinuteShortKey
		        StunLocalization.LocalizationKey secondShortKey = keys.SecondShortKey
		        this._TimeString = minuteShortKey
		        this. = secondShortKey
		    endif
            
		    System.Int64 local27 = 1
		      = type.
		    StunLocalization.LocalizedKeyValue[] local28 = new StunLocalization.LocalizedKeyValue[1]

		    StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		    local28[0] = constant34
		    local28[0] = local32
		    System.String format2 = localizedKeyValue3.FloatValue.Format
		    local28[0] = format2
		    System.Type _ValueType2 = localizedKeyValue3._ValueType
		    local28[0] = _ValueType2

		    System.Boolean boolean3 = .Set()
		      = keys.
		      = keys.
		    this._TimeString = format2
		    this. = _ValueType2
		endif
        
		System.Int64 local37 = 1
		  = type.
		StunLocalization.LocalizedKeyValue[] local38 = new StunLocalization.LocalizedKeyValue[1]

		StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()
		local38[0] = constant43
		local38[0] = local42
		local38[0] = local43
		local38[0] = local44

		System.Boolean boolean4 = .Set()
		StunLocalization.LocalizationKey commaSeperatedValues2 = keys.CommaSeperatedValues2
		StunLocalization.LocalizationKey commaSeperatedValues3 = keys.CommaSeperatedValues3
		this._TimeString = commaSeperatedValues2
		this. = commaSeperatedValues3
		throw new System.NullReferenceException()


