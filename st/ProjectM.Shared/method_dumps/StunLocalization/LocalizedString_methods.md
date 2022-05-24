Type: LocalizedString


	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.String get_Text()
		return constant1



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Void set_Text(System.String value)
		this.<Text>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean get_IsEmpty()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Void set_IsModified(System.Boolean value)
		this.<IsModified>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean get_IsModified()
		System.Boolean IsModified = this.<IsModified>k__BackingField
		return IsModified



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Int32 GetHashCode()
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Int32 hashCode = .GetHashCode()
		return hashCode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Equals(StunLocalization.LocalizedString other)

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean == False)
		    StunLocalization.LocalizedKeyValue[] values = this.Values

		    if (values == 0)

		        if (boolean == False)

		            System.Boolean boolean2 = System.String.op_Inequality()

		            if (boolean2 == False)
		            else

		                if (boolean != False)
		                      = boolean.

		                    if (values.Length == boolean)
		                        ulong local9 = 0

		                        while (local9 < values.Length)
		                            System.Int32 0 = 0
		                            StunLocalization.LocalizedKeyValue local11 = values[local9]
		                            StunLocalization.LocalizedKeyValue local12 = values[local9]
		                            StunLocalization.LocalizedKeyValue local13 = values[local9]
		                            StunLocalization.LocalizedKeyValue local14 = values[local9]

		                            System.Boolean boolean3 = local9.Equals()

		                            if (boolean3 != False)
		                                StunLocalization.LocalizedKeyValue[] values2 = this.Values
		                                local9 += 1
		                            endwhile
                                    
		                            goto INSN_180DB5329
                                    
		                            ulong local17 = 0
		                        endif
                                
		                        return local17
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static System.Boolean op_Inequality(StunLocalization.LocalizedString string1, StunLocalization.LocalizedString string2)
		ProjectM.AssetGuid _LocalizationGUID = string2._LocalizationGUID

		System.Boolean boolean = string1.Equals()
		System.Boolean local6 = boolean == False
		return local6



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static System.Boolean op_Equality(StunLocalization.LocalizedString string1, StunLocalization.LocalizedString string2)
		ProjectM.AssetGuid _LocalizationGUID = string2._LocalizationGUID

		System.Boolean boolean = string1.Equals()
		return boolean



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local4 = obj
		        local5 = obj

		        System.Boolean boolean = this.Equals()
		        return boolean
		    endif
            
		    ulong local7 = 0
		    return local7



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(StunLocalization.LocalizationKey key)
		ulong local1 = 0

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local5 = 0
		    StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[local5]
		else

		    if ( != 0)
		    endif
            

		    .RebuildText()
		endif
        
		key.Key = local1
		key. = local1
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(StunLocalization.LocalizationKey key, StunLocalization.LocalizedKeyValue[] values)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local7 = 0
		    StunLocalization.LocalizedKeyValue[] local9 = new StunLocalization.LocalizedKeyValue[local7]
		endif
        

		if (il2cppMethodInfo == 0)
            goto INSN_180DB3FF4
        endif

		._SetValues()

		INSN_180DB3FF4:

		if ( == 0)
            goto INSN_180DB4007
        endif

		.RebuildText()

		INSN_180DB4007:
		key.Key = 0
		key. = 0
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(StunLocalization.LocalizationKey key, StunLocalization.LocalizedKeyValue value)
		ulong local2 = 0
		System.Int32 1 = 1
		StunLocalization.LocalizedKeyValue[] local3 = new StunLocalization.LocalizedKeyValue[0]
		local3[0] = constant8
		local3[0] = 
		local3[0] = constant8
		local3[0] = 

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local8 = 0
		    StunLocalization.LocalizedKeyValue[] local10 = new StunLocalization.LocalizedKeyValue[local8]
		endif
        

		._SetValues(local3) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB4178
        endif

		.RebuildText()

		INSN_180DB4178:
		key.Key = local2
		key. = local2
		return key
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(StunLocalization.LocalizationKey key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1)
		ulong local3 = 0
		System.Int32 2 = 2
		StunLocalization.LocalizedKeyValue[] local4 = new StunLocalization.LocalizedKeyValue[0]
		local4[0] = constant8
		local4[0] = local6
		local4[0] = local7
		local4[0] = local8
		local4[8] = constant11
		local4[8] = local8
		local4[8] = constant11
		local4[8] = local8

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local13 = 0
		    StunLocalization.LocalizedKeyValue[] local15 = new StunLocalization.LocalizedKeyValue[local13]
		endif
        

		._SetValues(local4) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB4345
        endif

		.RebuildText()

		INSN_180DB4345:
		key.Key = local3
		key. = local3
		return key
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(StunLocalization.LocalizationKey key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2)
		ulong local4 = 0
		System.Int32 3 = 3
		StunLocalization.LocalizedKeyValue[] local5 = new StunLocalization.LocalizedKeyValue[0]
		local5[0] = constant8
		local5[0] = local7
		local5[0] = local8
		local5[0] = local9
		local5[8] = constant11
		local5[8] = local11
		local5[8] = local12
		local5[8] = local13
		local5[16] = local12
		local5[16] = local13
		local5[16] = local12
		local5[16] = local13

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local18 = 0
		    StunLocalization.LocalizedKeyValue[] local20 = new StunLocalization.LocalizedKeyValue[local18]
		endif
        

		._SetValues(local5) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB3BB3
        endif

		.RebuildText()

		INSN_180DB3BB3:
		key.Key = local4
		key. = local4
		return key
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(StunLocalization.LocalizationKey key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3)
		System.String format = v2.IntValue.Format
		System.String format2 = v2.FloatValue.Format
		System.Type _ValueType = v2._ValueType

		StunLocalization.LocalizedString localizedString = StunLocalization.LocalizedString.Create()
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID
		key.Key = constant8
		key. = _LocalizationGUID
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(StunLocalization.LocalizationKey key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4)

		StunLocalization.LocalizedString localizedString = StunLocalization.LocalizedString.Create()
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID
		key.Key = constant7
		key. = _LocalizationGUID
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(StunLocalization.LocalizationKey key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4, StunLocalization.LocalizedKeyValue v5)

		StunLocalization.LocalizedString localizedString = StunLocalization.LocalizedString.Create()
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID
		key.Key = constant7
		key. = _LocalizationGUID
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(StunLocalization.LocalizationKey key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4, StunLocalization.LocalizedKeyValue v5, StunLocalization.LocalizedKeyValue v6)

		StunLocalization.LocalizedString localizedString = StunLocalization.LocalizedString.Create()
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID
		key.Key = constant7
		key. = _LocalizationGUID
		return key



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(ProjectM.AssetGuid guid)
		ulong local1 = 0

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local5 = 0
		    StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[local5]
		else

		    if ( != 0)
		    endif
            

		    .RebuildText()
		endif
        
		guid._a = local1
		guid. = local1
		return guid



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(ProjectM.AssetGuid guid, StunLocalization.LocalizedKeyValue[] values)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local7 = 0
		    StunLocalization.LocalizedKeyValue[] local9 = new StunLocalization.LocalizedKeyValue[local7]
		endif
        

		if (il2cppMethodInfo == 0)
            goto INSN_180DB3FF4
        endif

		._SetValues()

		INSN_180DB3FF4:

		if ( == 0)
            goto INSN_180DB4007
        endif

		.RebuildText()

		INSN_180DB4007:
		guid._a = 0
		guid. = 0
		return guid



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(ProjectM.AssetGuid guid, StunLocalization.LocalizedKeyValue value)
		ulong local2 = 0
		System.Int32 1 = 1
		StunLocalization.LocalizedKeyValue[] local3 = new StunLocalization.LocalizedKeyValue[0]
		local3[0] = constant8
		local3[0] = 
		local3[0] = constant8
		local3[0] = 

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local8 = 0
		    StunLocalization.LocalizedKeyValue[] local10 = new StunLocalization.LocalizedKeyValue[local8]
		endif
        

		._SetValues(local3) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB4178
        endif

		.RebuildText()

		INSN_180DB4178:
		guid._a = local2
		guid. = local2
		return guid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(ProjectM.AssetGuid guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1)
		ulong local3 = 0
		System.Int32 2 = 2
		StunLocalization.LocalizedKeyValue[] local4 = new StunLocalization.LocalizedKeyValue[0]
		local4[0] = constant8
		local4[0] = local6
		local4[0] = local7
		local4[0] = local8
		local4[8] = constant11
		local4[8] = local8
		local4[8] = constant11
		local4[8] = local8

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local13 = 0
		    StunLocalization.LocalizedKeyValue[] local15 = new StunLocalization.LocalizedKeyValue[local13]
		endif
        

		._SetValues(local4) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB4345
        endif

		.RebuildText()

		INSN_180DB4345:
		guid._a = local3
		guid. = local3
		return guid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(ProjectM.AssetGuid guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2)
		ulong local4 = 0
		System.Int32 3 = 3
		StunLocalization.LocalizedKeyValue[] local5 = new StunLocalization.LocalizedKeyValue[0]
		local5[0] = constant8
		local5[0] = local7
		local5[0] = local8
		local5[0] = local9
		local5[8] = constant11
		local5[8] = local11
		local5[8] = local12
		local5[8] = local13
		local5[16] = local12
		local5[16] = local13
		local5[16] = local12
		local5[16] = local13

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local18 = 0
		    StunLocalization.LocalizedKeyValue[] local20 = new StunLocalization.LocalizedKeyValue[local18]
		endif
        

		._SetValues(local5) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB3BB3
        endif

		.RebuildText()

		INSN_180DB3BB3:
		guid._a = local4
		guid. = local4
		return guid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(ProjectM.AssetGuid guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3)
		ulong local5 = 0
		System.Int32 4 = 4
		StunLocalization.LocalizedKeyValue[] local6 = new StunLocalization.LocalizedKeyValue[0]
		local6[0] = constant8
		local6[0] = local8
		local6[0] = local9
		local6[0] = local10
		local6[8] = constant11
		local6[8] = local12
		local6[8] = local13
		local6[8] = local14
		local6[16] = local13
		local6[16] = local14
		local6[16] = local13
		local6[16] = local14
		local6[24] = local13
		local6[24] = local14
		local6[24] = local13
		local6[24] = local14

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local20 = 0
		    StunLocalization.LocalizedKeyValue[] local22 = new StunLocalization.LocalizedKeyValue[local20]
		endif
        

		._SetValues(local6) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB5021
        endif

		.RebuildText()

		INSN_180DB5021:
		guid._a = local5
		guid. = local5
		return guid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(ProjectM.AssetGuid guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4)
		ulong local6 = 0
		System.Int32 5 = 5
		StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[0]
		local7[0] = constant8
		local7[0] = local9
		local7[0] = local10
		local7[0] = local11
		local7[8] = constant11
		local7[8] = local13
		local7[8] = local14
		local7[8] = local15
		local7[16] = local14
		local7[16] = local15
		local7[16] = local14
		local7[16] = local15
		local7[24] = local14
		local7[24] = local15
		local7[24] = local14
		local7[24] = local15
		local7[32] = local14
		local7[32] = local15
		local7[32] = local14
		local7[32] = local15

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local22 = 0
		    StunLocalization.LocalizedKeyValue[] local24 = new StunLocalization.LocalizedKeyValue[local22]
		endif
        

		._SetValues(local7) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB45DF
        endif

		.RebuildText()

		INSN_180DB45DF:
		guid._a = local6
		guid. = local6
		return guid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(ProjectM.AssetGuid guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4, StunLocalization.LocalizedKeyValue v5)
		ulong local7 = 0
		System.Int32 6 = 6
		StunLocalization.LocalizedKeyValue[] local8 = new StunLocalization.LocalizedKeyValue[0]
		local8[0] = constant8
		local8[0] = local10
		local8[0] = local11
		local8[0] = local12
		local8[8] = constant11
		local8[8] = local14
		local8[8] = local15
		local8[8] = local16
		local8[16] = local15
		local8[16] = local16
		local8[16] = local15
		local8[16] = local16
		local8[24] = local15
		local8[24] = local16
		local8[24] = local15
		local8[24] = local16
		local8[32] = local15
		local8[32] = local16
		local8[32] = local15
		local8[32] = local16
		local8[40] = local15
		local8[40] = local16
		local8[40] = local15
		local8[40] = local16

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local24 = 0
		    StunLocalization.LocalizedKeyValue[] local26 = new StunLocalization.LocalizedKeyValue[local24]
		endif
        

		._SetValues(local8) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB3E9D
        endif

		.RebuildText()

		INSN_180DB3E9D:
		guid._a = local7
		guid. = local7
		return guid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	static StunLocalization.LocalizedString Create(ProjectM.AssetGuid guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4, StunLocalization.LocalizedKeyValue v5, StunLocalization.LocalizedKeyValue v6)
		ulong local8 = 0
		System.Int32 7 = 7
		StunLocalization.LocalizedKeyValue[] local9 = new StunLocalization.LocalizedKeyValue[0]
		local9[0] = constant8
		local9[0] = local11
		local9[0] = local12
		local9[0] = local13
		local9[8] = constant11
		local9[8] = local15
		local9[8] = local16
		local9[8] = local17
		local9[16] = local16
		local9[16] = local17
		local9[16] = local16
		local9[16] = local17
		local9[24] = local16
		local9[24] = local17
		local9[24] = local16
		local9[24] = local17
		local9[32] = local16
		local9[32] = local17
		local9[32] = local16
		local9[32] = local17
		local9[40] = local16
		local9[40] = local17
		local9[40] = local16
		local9[40] = local17
		local9[48] = local16
		local9[48] = local17
		local9[48] = local16
		local9[48] = local17

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local26 = 0
		    StunLocalization.LocalizedKeyValue[] local28 = new StunLocalization.LocalizedKeyValue[local26]
		endif
        

		._SetValues(local9) //(LocalizedKeyValue[] values)

		if ( == 0)
            goto INSN_180DB4A6B
        endif

		.RebuildText()

		INSN_180DB4A6B:
		guid._a = local8
		guid. = local8
		return guid
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	ProjectM.AssetGuid GetLocalizationGUID()
		this.<Text>k__BackingField = 
		return this



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	StunLocalization.LocalizedKeyValue[] GetValues()
		StunLocalization.LocalizedKeyValue[] values = this.Values
		return values



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Void SetSimple(ProjectM.AssetGuid guid)
		this.<IsModified>k__BackingField = False
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local6 = 0
		    this._LocalizationGUID = constant8
		    StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[local6]
		    this.Values = local7
		    this.<IsModified>k__BackingField = True
		endif
        

		if (this.<IsModified>k__BackingField == False)
            goto INSN_180DB586F
        endif

		this.RebuildText()

		INSN_180DB586F:
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.String ToString()
		return constant1



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Void ForceSet(System.String text)
		this.<IsModified>k__BackingField = False
		this.<Text>k__BackingField = text

		[instruction error - managed method being called is null]
		this._LocalizationGUID = 
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizationKey key)
		this.<IsModified>k__BackingField = False
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local6 = 0
		    this._LocalizationGUID = constant8
		    StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[local6]
		    this.Values = local7
		    this.<IsModified>k__BackingField = True
		endif
        
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB6B25
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB6B25:
		return IsModified2



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizationKey key, StunLocalization.LocalizedKeyValue[] values)

		System.Boolean boolean = this.Set()
		return boolean



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizationKey& key, StunLocalization.LocalizedKeyValue v0)
		StunLocalization.LocalizedKeyValue[] local3 = new StunLocalization.LocalizedKeyValue[1]
		local3[0] = constant9
		local3[0] = local5
		local3[0] = local6
		local3[0] = local7

		System.Boolean boolean = this.Set()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizationKey& key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1)
		StunLocalization.LocalizedKeyValue[] local4 = new StunLocalization.LocalizedKeyValue[2]
		local4[0] = constant9
		local4[0] = local6
		local4[0] = local7
		local4[0] = local8
		local4[8] = constant12
		local4[8] = local10
		local4[8] = local11
		local4[8] = local12

		System.Boolean boolean = this.Set()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizationKey& key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2)
		StunLocalization.LocalizedKeyValue[] local5 = new StunLocalization.LocalizedKeyValue[3]
		local5[0] = constant9
		local5[0] = local7
		local5[0] = local8
		local5[0] = local9
		local5[8] = constant12
		local5[8] = local11
		local5[8] = local12
		local5[8] = local13
		local5[16] = local12
		local5[16] = local13
		local5[16] = local12
		local5[16] = local13

		System.Boolean boolean = this.Set()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizationKey& key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3)
		StunLocalization.LocalizedKeyValue[] local6 = new StunLocalization.LocalizedKeyValue[4]
		local6[0] = constant9
		local6[0] = local8
		local6[0] = local9
		local6[0] = local10
		local6[8] = constant12
		local6[8] = local12
		local6[8] = local13
		local6[8] = local14
		local6[16] = local13
		local6[16] = local14
		local6[16] = local13
		local6[16] = local14
		local6[24] = local13
		local6[24] = local14
		local6[24] = local13
		local6[24] = local14

		System.Boolean boolean = this.Set()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizationKey& key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4)
		StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[5]
		local7[0] = constant9
		local7[0] = local9
		local7[0] = local10
		local7[0] = local11
		local7[8] = constant12
		local7[8] = local13
		local7[8] = local14
		local7[8] = local15
		local7[16] = local14
		local7[16] = local15
		local7[16] = local14
		local7[16] = local15
		local7[24] = local14
		local7[24] = local15
		local7[24] = local14
		local7[24] = local15
		local7[32] = local14
		local7[32] = local15
		local7[32] = local14
		local7[32] = local15

		System.Boolean boolean = this.Set()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizationKey& key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4, StunLocalization.LocalizedKeyValue v5)
		StunLocalization.LocalizedKeyValue[] local8 = new StunLocalization.LocalizedKeyValue[6]
		local8[0] = constant9
		local8[0] = local10
		local8[0] = local11
		local8[0] = local12
		local8[8] = constant12
		local8[8] = local14
		local8[8] = local15
		local8[8] = local16
		local8[16] = local15
		local8[16] = local16
		local8[16] = local15
		local8[16] = local16
		local8[24] = local15
		local8[24] = local16
		local8[24] = local15
		local8[24] = local16
		local8[32] = local15
		local8[32] = local16
		local8[32] = local15
		local8[32] = local16
		local8[40] = local15
		local8[40] = local16
		local8[40] = local15
		local8[40] = local16

		System.Boolean boolean = this.Set()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizationKey& key, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4, StunLocalization.LocalizedKeyValue v5, StunLocalization.LocalizedKeyValue v6)
		StunLocalization.LocalizedKeyValue[] local9 = new StunLocalization.LocalizedKeyValue[7]
		local9[0] = constant9
		local9[0] = local11
		local9[0] = local12
		local9[0] = local13
		local9[8] = constant12
		local9[8] = local15
		local9[8] = local16
		local9[8] = local17
		local9[16] = local16
		local9[16] = local17
		local9[16] = local16
		local9[16] = local17
		local9[24] = local16
		local9[24] = local17
		local9[24] = local16
		local9[24] = local17
		local9[32] = local16
		local9[32] = local17
		local9[32] = local16
		local9[32] = local17
		local9[40] = local16
		local9[40] = local17
		local9[40] = local16
		local9[40] = local17
		local9[48] = local16
		local9[48] = local17
		local9[48] = local16
		local9[48] = local17

		System.Boolean boolean = this.Set()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(ProjectM.AssetGuid guid)
		this.<IsModified>k__BackingField = False
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local6 = 0
		    this._LocalizationGUID = constant8
		    StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[local6]
		    this.Values = local7
		    this.<IsModified>k__BackingField = True
		endif
        
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB6B25
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB6B25:
		return IsModified2



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(StunLocalization.LocalizedKeyValue[] values)
		ulong local2 = 0
		this.<IsModified>k__BackingField = False

		if (values != 0)

		    this._SetValues(values) //(LocalizedKeyValue[] values)
		endif
        

		if (local2 == 0)
            goto INSN_180DB5AC2
        endif

		this.RebuildText()
		System.Boolean IsModified = this.<IsModified>k__BackingField

		INSN_180DB5AC2:
		return IsModified



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(ProjectM.AssetGuid guid, StunLocalization.LocalizedKeyValue[] values)
		this.<IsModified>k__BackingField = False
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local7 = 0
		    this._LocalizationGUID = constant8
		    StunLocalization.LocalizedKeyValue[] local8 = new StunLocalization.LocalizedKeyValue[local7]
		    this.Values = local8
		    this.<IsModified>k__BackingField = True
		endif
        

		if (values == 0)
            goto INSN_180DB705A
        endif

		this._SetValues(values) //(LocalizedKeyValue[] values)

		INSN_180DB705A:
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB7070
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB7070:
		return IsModified2



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(ProjectM.AssetGuid& guid, StunLocalization.LocalizedKeyValue v0)
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    this._LocalizationGUID = constant3
		    ulong local7 = 0
		    StunLocalization.LocalizedKeyValue[] local8 = new StunLocalization.LocalizedKeyValue[local7]
		    this.Values = local8
		    this.<IsModified>k__BackingField = True
		endif
        
		StunLocalization.LocalizedKeyValue[] values = this.Values

		if (values == 0)
            goto INSN_180DB6362
        endif

		if (values.Length != 1)
            goto INSN_180DB6362
        endif

		INSN_180DB6362:
		System.Int64 local11 = 1
		StunLocalization.LocalizedKeyValue[] local12 = new StunLocalization.LocalizedKeyValue[1]
		this.Values = local12
		StunLocalization.LocalizedKeyValue[] values2 = this.Values
		System.Int64 local14 = 1
		this.<IsModified>k__BackingField = local14

		System.Boolean boolean2 = .UpdateValue(v0) //(LocalizedKeyValue& newValue)

		if (boolean2 == False)
            goto INSN_180DB63B2
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB63B2:
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB63C8
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB63C8:
		return IsModified2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(ProjectM.AssetGuid& guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1)
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    this._LocalizationGUID = constant3
		    ulong local8 = 0
		    StunLocalization.LocalizedKeyValue[] local9 = new StunLocalization.LocalizedKeyValue[local8]
		    this.Values = local9
		    this.<IsModified>k__BackingField = True
		endif
        
		StunLocalization.LocalizedKeyValue[] values = this.Values

		if (values == 0)
            goto INSN_180DB74BA
        endif

		if (values.Length != 2)
            goto INSN_180DB74BA
        endif

		INSN_180DB74BA:
		System.Int64 local12 = 2
		StunLocalization.LocalizedKeyValue[] local13 = new StunLocalization.LocalizedKeyValue[2]
		this.Values = local13
		StunLocalization.LocalizedKeyValue[] values2 = this.Values
		System.Int64 local15 = 1
		this.<IsModified>k__BackingField = local15

		System.Boolean boolean2 = .UpdateValue(v0) //(LocalizedKeyValue& newValue)

		if (boolean2 == False)
            goto INSN_180DB7506
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB7506:
		StunLocalization.LocalizedKeyValue[] values3 = this.Values

		System.Boolean boolean3 = values3.UpdateValue(v1) //(LocalizedKeyValue& newValue)

		if (boolean3 == False)
            goto INSN_180DB7530
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB7530:
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB7546
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB7546:
		return IsModified2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(ProjectM.AssetGuid& guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2)
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    this._LocalizationGUID = constant3
		    ulong local9 = 0
		    StunLocalization.LocalizedKeyValue[] local10 = new StunLocalization.LocalizedKeyValue[local9]
		    this.Values = local10
		    this.<IsModified>k__BackingField = True
		endif
        
		StunLocalization.LocalizedKeyValue[] values = this.Values

		if (values == 0)
            goto INSN_180DB764A
        endif

		if (values.Length != 3)
            goto INSN_180DB764A
        endif

		INSN_180DB764A:
		System.Int64 local13 = 3
		StunLocalization.LocalizedKeyValue[] local14 = new StunLocalization.LocalizedKeyValue[3]
		this.Values = local14
		StunLocalization.LocalizedKeyValue[] values2 = this.Values
		System.Int64 local16 = 1
		this.<IsModified>k__BackingField = local16

		System.Boolean boolean2 = .UpdateValue(v0) //(LocalizedKeyValue& newValue)

		if (boolean2 == False)
            goto INSN_180DB769E
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB769E:
		StunLocalization.LocalizedKeyValue[] values3 = this.Values

		System.Boolean boolean3 = values3.UpdateValue(v1) //(LocalizedKeyValue& newValue)

		if (boolean3 == False)
            goto INSN_180DB76CC
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB76CC:
		StunLocalization.LocalizedKeyValue[] values4 = this.Values

		System.Boolean boolean4 = values4.UpdateValue()

		if (boolean4 == False)
            goto INSN_180DB76FE
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB76FE:
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB7714
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB7714:
		return IsModified2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(ProjectM.AssetGuid& guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3)
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    this._LocalizationGUID = constant3
		    ulong local10 = 0
		    StunLocalization.LocalizedKeyValue[] local11 = new StunLocalization.LocalizedKeyValue[local10]
		    this.Values = local11
		    this.<IsModified>k__BackingField = True
		endif
        
		StunLocalization.LocalizedKeyValue[] values = this.Values

		if (values == 0)
            goto INSN_180DB6BEA
        endif

		if (values.Length != 4)
            goto INSN_180DB6BEA
        endif

		INSN_180DB6BEA:
		System.Int64 local14 = 4
		StunLocalization.LocalizedKeyValue[] local15 = new StunLocalization.LocalizedKeyValue[4]
		this.Values = local15
		StunLocalization.LocalizedKeyValue[] values2 = this.Values
		System.Int64 local17 = 1
		this.<IsModified>k__BackingField = local17

		System.Boolean boolean2 = .UpdateValue(v0) //(LocalizedKeyValue& newValue)

		if (boolean2 == False)
            goto INSN_180DB6C3E
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6C3E:
		StunLocalization.LocalizedKeyValue[] values3 = this.Values

		System.Boolean boolean3 = values3.UpdateValue(v1) //(LocalizedKeyValue& newValue)

		if (boolean3 == False)
            goto INSN_180DB6C6C
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6C6C:
		StunLocalization.LocalizedKeyValue[] values4 = this.Values

		System.Boolean boolean4 = values4.UpdateValue()

		if (boolean4 == False)
            goto INSN_180DB6CA2
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6CA2:
		StunLocalization.LocalizedKeyValue[] values5 = this.Values

		System.Boolean boolean5 = values5.UpdateValue()

		if (boolean5 == False)
            goto INSN_180DB6CD8
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6CD8:
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB6CEE
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB6CEE:
		return IsModified2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(ProjectM.AssetGuid& guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4)
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    this._LocalizationGUID = constant3
		    ulong local11 = 0
		    StunLocalization.LocalizedKeyValue[] local12 = new StunLocalization.LocalizedKeyValue[local11]
		    this.Values = local12
		    this.<IsModified>k__BackingField = True
		endif
        
		StunLocalization.LocalizedKeyValue[] values = this.Values

		if (values == 0)
            goto INSN_180DB6E0A
        endif

		if (values.Length != 5)
            goto INSN_180DB6E0A
        endif

		INSN_180DB6E0A:
		System.Int64 local15 = 5
		StunLocalization.LocalizedKeyValue[] local16 = new StunLocalization.LocalizedKeyValue[5]
		this.Values = local16
		StunLocalization.LocalizedKeyValue[] values2 = this.Values
		System.Int64 local18 = 1
		this.<IsModified>k__BackingField = local18

		System.Boolean boolean2 = .UpdateValue(v0) //(LocalizedKeyValue& newValue)

		if (boolean2 == False)
            goto INSN_180DB6E5E
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6E5E:
		StunLocalization.LocalizedKeyValue[] values3 = this.Values

		System.Boolean boolean3 = values3.UpdateValue(v1) //(LocalizedKeyValue& newValue)

		if (boolean3 == False)
            goto INSN_180DB6E8C
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6E8C:
		StunLocalization.LocalizedKeyValue[] values4 = this.Values

		System.Boolean boolean4 = values4.UpdateValue()

		if (boolean4 == False)
            goto INSN_180DB6EC2
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6EC2:
		StunLocalization.LocalizedKeyValue[] values5 = this.Values

		System.Boolean boolean5 = values5.UpdateValue()

		if (boolean5 == False)
            goto INSN_180DB6EF8
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6EF8:
		StunLocalization.LocalizedKeyValue[] values6 = this.Values

		System.Boolean boolean6 = values6.UpdateValue()

		if (boolean6 == False)
            goto INSN_180DB6F2E
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6F2E:
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB6F44
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB6F44:
		return IsModified2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(ProjectM.AssetGuid& guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4, StunLocalization.LocalizedKeyValue v5)
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    this._LocalizationGUID = constant3
		    ulong local12 = 0
		    StunLocalization.LocalizedKeyValue[] local13 = new StunLocalization.LocalizedKeyValue[local12]
		    this.Values = local13
		    this.<IsModified>k__BackingField = True
		endif
        
		StunLocalization.LocalizedKeyValue[] values = this.Values

		if (values == 0)
            goto INSN_180DB713A
        endif

		if (values.Length != 6)
            goto INSN_180DB713A
        endif

		INSN_180DB713A:
		System.Int64 local16 = 6
		StunLocalization.LocalizedKeyValue[] local17 = new StunLocalization.LocalizedKeyValue[6]
		this.Values = local17
		StunLocalization.LocalizedKeyValue[] values2 = this.Values
		System.Int64 local19 = 1
		this.<IsModified>k__BackingField = local19

		System.Boolean boolean2 = .UpdateValue(v0) //(LocalizedKeyValue& newValue)

		if (boolean2 == False)
            goto INSN_180DB718E
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB718E:
		StunLocalization.LocalizedKeyValue[] values3 = this.Values

		System.Boolean boolean3 = values3.UpdateValue(v1) //(LocalizedKeyValue& newValue)

		if (boolean3 == False)
            goto INSN_180DB71BC
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB71BC:
		StunLocalization.LocalizedKeyValue[] values4 = this.Values

		System.Boolean boolean4 = values4.UpdateValue()

		if (boolean4 == False)
            goto INSN_180DB71F2
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB71F2:
		StunLocalization.LocalizedKeyValue[] values5 = this.Values

		System.Boolean boolean5 = values5.UpdateValue()

		if (boolean5 == False)
            goto INSN_180DB7228
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB7228:
		StunLocalization.LocalizedKeyValue[] values6 = this.Values

		System.Boolean boolean6 = values6.UpdateValue()

		if (boolean6 == False)
            goto INSN_180DB725E
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB725E:
		StunLocalization.LocalizedKeyValue[] values7 = this.Values

		System.Boolean boolean7 = values7.UpdateValue()

		if (boolean7 == False)
            goto INSN_180DB7294
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB7294:
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB72AA
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB72AA:
		return IsModified2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean Set(ProjectM.AssetGuid& guid, StunLocalization.LocalizedKeyValue v0, StunLocalization.LocalizedKeyValue v1, StunLocalization.LocalizedKeyValue v2, StunLocalization.LocalizedKeyValue v3, StunLocalization.LocalizedKeyValue v4, StunLocalization.LocalizedKeyValue v5, StunLocalization.LocalizedKeyValue v6)
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    this._LocalizationGUID = constant3
		    ulong local13 = 0
		    StunLocalization.LocalizedKeyValue[] local14 = new StunLocalization.LocalizedKeyValue[local13]
		    this.Values = local14
		    this.<IsModified>k__BackingField = True
		endif
        
		StunLocalization.LocalizedKeyValue[] values = this.Values

		if (values == 0)
            goto INSN_180DB5F5A
        endif

		if (values.Length != 7)
            goto INSN_180DB5F5A
        endif

		INSN_180DB5F5A:
		System.Int64 local17 = 7
		StunLocalization.LocalizedKeyValue[] local18 = new StunLocalization.LocalizedKeyValue[7]
		this.Values = local18
		StunLocalization.LocalizedKeyValue[] values2 = this.Values
		System.Int64 local20 = 1
		this.<IsModified>k__BackingField = local20

		System.Boolean boolean2 = .UpdateValue(v0) //(LocalizedKeyValue& newValue)

		if (boolean2 == False)
            goto INSN_180DB5FAE
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB5FAE:
		StunLocalization.LocalizedKeyValue[] values3 = this.Values

		System.Boolean boolean3 = values3.UpdateValue(v1) //(LocalizedKeyValue& newValue)

		if (boolean3 == False)
            goto INSN_180DB5FDC
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB5FDC:
		StunLocalization.LocalizedKeyValue[] values4 = this.Values

		System.Boolean boolean4 = values4.UpdateValue()

		if (boolean4 == False)
            goto INSN_180DB6012
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6012:
		StunLocalization.LocalizedKeyValue[] values5 = this.Values

		System.Boolean boolean5 = values5.UpdateValue()

		if (boolean5 == False)
            goto INSN_180DB6048
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB6048:
		StunLocalization.LocalizedKeyValue[] values6 = this.Values

		System.Boolean boolean6 = values6.UpdateValue()

		if (boolean6 == False)
            goto INSN_180DB607E
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB607E:
		StunLocalization.LocalizedKeyValue[] values7 = this.Values

		System.Boolean boolean7 = values7.UpdateValue()

		if (boolean7 == False)
            goto INSN_180DB60B4
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB60B4:
		StunLocalization.LocalizedKeyValue[] values8 = this.Values

		System.Boolean boolean8 = values8.UpdateValue()

		if (boolean8 == False)
            goto INSN_180DB60EA
        endif
		this.<IsModified>k__BackingField = True

		INSN_180DB60EA:
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB6100
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB6100:
		return IsModified2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean EnsureCachedValuesSize(System.Int32 size)
		StunLocalization.LocalizedKeyValue[] values = this.Values

		if (values != 0)

		    if (values.Length == size)
		        ulong local3 = 0
		        return local3
		    endif
            
		    StunLocalization.LocalizedKeyValue[] local4 = new StunLocalization.LocalizedKeyValue[size]
		    this.Values = local4
		    return True



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Void SetStringValues(ProjectM.AssetGuid guid, System.String[] values)
		System.Int32 length = values.Length

		if (length == 1)
		    length -= guid
		    StunLocalization.LocalizedKeyValue[] local4 = new StunLocalization.LocalizedKeyValue[length]
		    ulong local5 = 0
		    System.Int32 length2 = values.Length

		    if (local5 < length2)
		        System.Int32 1 = 1
		        System.String string = values[]
		        System.String string2 = values[local5]

		        StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		        local5 -= string2
		        local5 += 32
		        local5 += local4
		        local5.m_value = constant10
		        System.String format = localizedKeyValue.IntValue.Format
		        local5. = format
		        System.String format2 = localizedKeyValue.FloatValue.Format
		        local5. = format2
		        System.Type _ValueType = localizedKeyValue._ValueType
		        local5. = _ValueType
		        local5 += 2
		    endif
            
		    ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		    System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		    if (boolean == False)
                goto INSN_180DB5A06
            endif
		    ulong local19 = 0
		    this._LocalizationGUID = constant18
		    StunLocalization.LocalizedKeyValue[] local20 = new StunLocalization.LocalizedKeyValue[local19]
		    this.Values = local20

		    INSN_180DB5A06:

		    if (local4 == 0)
                goto INSN_180DB5A19
            endif

		    this._SetValues(local4) //(LocalizedKeyValue[] values)

		    INSN_180DB5A19:

		    if (this.<IsModified>k__BackingField == False)
                goto INSN_180DB5A29
            endif

		    this.RebuildText()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean SetValues(StunLocalization.LocalizedKeyValue[] values)
		ulong local2 = 0
		this.<IsModified>k__BackingField = False

		if (values != 0)

		    this._SetValues(values) //(LocalizedKeyValue[] values)
		endif
        

		if (local2 == 0)
            goto INSN_180DB5AC2
        endif

		this.RebuildText()
		System.Boolean IsModified = this.<IsModified>k__BackingField

		INSN_180DB5AC2:
		return IsModified



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Boolean AddValue(StunLocalization.LocalizedKeyValue value)
		StunLocalization.LocalizedKeyValue[] values = this.Values
		this.<IsModified>k__BackingField = False

		if (values == 0)
		    StunLocalization.LocalizedKeyValue[] local3 = new StunLocalization.LocalizedKeyValue[values]
		    this.Values = local3
		endif
        
		ulong local5 = 0

		if (local5 < values.Length)

		    [instruction error - managed method being called is null]
		    StunLocalization.LocalizedKeyValue[] values2 = this.Values

		    if (local5 == 0)
		        local5 += 1
		    endwhile
            
		    goto INSN_180DB380F
            
		     += local5

		    System.Boolean boolean = .UpdateValue(value) //(LocalizedKeyValue& newValue)

		    if (boolean == False)
                goto INSN_180DB37D6
            endif
		    this.<IsModified>k__BackingField = True

		    INSN_180DB37D6:
		    StunLocalization.LocalizedKeyValue[] values3 = this.Values
		     += local5

		    System.Boolean boolean2 = .UpdateFormat(value) //(LocalizedKeyValue& newValue)

		    if (boolean2 == False)
                goto INSN_180DB38A0
            endif
		    this.<IsModified>k__BackingField = True
		else
		    System.Int32 length = values.Length
		    length += 1
		    StunLocalization.LocalizedKeyValue[] local15 = new StunLocalization.LocalizedKeyValue[length]
		    StunLocalization.LocalizedKeyValue[] values4 = this.Values
		    System.Int32 length2 = values4.Length

		    System.Array.Copy(values4, local15, length2) //(Array sourceArray, Array destinationArray, Int32 length)
		    System.Int32 length3 = local15.Length
		    System.Int32 local20 = length3 - 1
		    System.String format = value.IntValue.Format
		    length3 += local15
		    length3.m_value = constant21
		    System.String format2 = value.FloatValue.Format
		    length3. = format
		    System.Type _ValueType = value._ValueType
		    length3. = format2
		    length3. = _ValueType

		    this._SetValues(local15) //(LocalizedKeyValue[] values)
		endif
        
		System.Boolean IsModified = this.<IsModified>k__BackingField

		if (IsModified == False)
            goto INSN_180DB38B6
        endif

		this.RebuildText()
		System.Boolean IsModified2 = this.<IsModified>k__BackingField

		INSN_180DB38B6:
		return IsModified2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Void _SetLocalizationKey(ProjectM.AssetGuid guid)
		ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		System.Boolean boolean = ProjectM.AssetGuid.op_Inequality()

		if (boolean != False)
		    ulong local6 = 0
		    this._LocalizationGUID = constant8
		    StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[local6]
		    this.Values = local7
		    this.<IsModified>k__BackingField = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Void _SetValues(StunLocalization.LocalizedKeyValue[] values)

		if (values != 0)
		    StunLocalization.LocalizedKeyValue[] values = this.Values

		    if (values != 0)
		        System.Int32 length = values.Length

		        if (values.Length == length)
                    goto INSN_180DB7874
                endif
		    endif
            
		    System.Int32 length2 = values.Length
		    StunLocalization.LocalizedKeyValue[] local5 = new StunLocalization.LocalizedKeyValue[length2]
		    this.Values = local5

		    INSN_180DB7874:
		    ulong local6 = 0
		    System.Int32 length3 = values.Length

		    if (local6 >= length3)
                goto INSN_180DB7908
            endif
		    StunLocalization.LocalizedKeyValue[] values2 = this.Values
		     += local6
		    System.Int32 0 = 0

		    System.Boolean boolean = .UpdateValue(local5) //(LocalizedKeyValue& newValue)

		    if (boolean == False)
                goto INSN_180DB78CE
            endif

		    INSN_180DB78CE:
		    StunLocalization.LocalizedKeyValue[] values3 = this.Values
		     += local6

		    System.Boolean boolean2 = .UpdateFormat(local5) //(LocalizedKeyValue& newValue)

		    if (boolean2 == False)
                goto INSN_180DB7901
            endif

		    INSN_180DB7901:
		    local6 += 1

		    INSN_180DB7908:
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizedString
	System.Void RebuildText()
		ulong local1 = 0

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    ProjectM.AssetGuid _LocalizationGUID = this._LocalizationGUID

		    System.String string = StunLocalization.Localization.Get(_LocalizationGUID, True) //(AssetGuid guid, Boolean logIfNotExists)
		    this.<Text>k__BackingField = string

		    if (this.Values == 0)
                goto INSN_180DB57AF
            endif
		    ulong local7 = 0

		    [instruction error - managed method being called is null]

		    if (string != 0)
                goto INSN_180DB57AF
            endif
		    ulong local8 = 0
		    StunLocalization.LocalizedKeyValue[] values = this.Values
		    System.Int32 length = values.Length

		    if (local8 >= length)
                goto INSN_180DB5797
            endif
		    StunLocalization.LocalizedKeyValue local12 = values[local8]
		    StunLocalization.LocalizedKeyValue local13 = values[local8]
		    StunLocalization.LocalizedKeyValue local14 = values[local8]
		    StunLocalization.LocalizedKeyValue local15 = values[local8]
		    StunLocalization.LocalizedKeyValue local16 = values[local8]

		    System.String string2 = System.String.Concat("{", local7, "}") //(String str0, String str1, String str2)

		    System.String valueString = .GetValueString()

		    System.String string3 = .Replace(string2, valueString) //(String oldValue, String newValue)
		    this.<Text>k__BackingField = string3
		    local8 += 1
		endif
        
		System.String empty = System.String.Empty
		this.<Text>k__BackingField = empty
		return

		INSN_180DB5797:

		INSN_180DB57AF:
		return
		throw new System.IndexOutOfRangeException()


