Type: ConsoleSetting


	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	Engine.Console.Settings.SettingStorageType get_StorageType()
		Engine.Console.Settings.SettingStorageType _StorageType = this._StorageType
		return _StorageType



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.String get_SettingName()
		System.String _SettingName = this._SettingName
		return _SettingName



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.String get_SettingDescription()
		System.String _SettingDescription = this._SettingDescription
		return _SettingDescription



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void .ctor(System.String settingName, System.String settingDescription, System.Boolean storeOnDisk, Engine.Console.Settings.SettingStorageType storageType, System.Object defaultValue, System.Action`1<Engine.Console.Settings.ConsoleSetting> settingChangedDelegate)
		ulong local7 = 0

		base.FieldGetter(local7, settingDescription, storeOnDisk) //(String typeName, String fieldName, Object& val)
		this._SettingName = settingName
		this._StorageType = 0
		this._SettingDescription = settingDescription
		this._DefaultValue = 0
		this._StoreOnDisk = storeOnDisk
		this._NonStoredValue = 0
		Engine.Console.Settings.SettingStorageType _StorageType = this._StorageType

		System.Type realType = Engine.Console.Settings.SettingStorageTypeExtensions.GetRealType(_StorageType) //(SettingStorageType storageType)
		this._RealStorageType = realType
		this._SettingChangedDelegate = 0

		if (constant7 == 0)
		    System.Type _RealStorageType = this._RealStorageType

		    System.Type underlyingType = System.Nullable.GetUnderlyingType(_RealStorageType) //(Type nullableType)
		    ulong local15 = 0

		    System.Boolean boolean = underlyingType.Equals(local15) //(Object obj)

		    if (boolean != False)
                goto INSN_1828789BA
            endif
		else

		    System.Type type = .GetType()

		    [instruction error - managed method being called is null]

		    if (type != 0)
                goto INSN_182878B28
            endif
		endif
        
		return

		INSN_1828789BA:
		System.String[] local20 = new System.String[5]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string = System.String.Concat(local20) //(String[] values)
		System.Exception exception = new System.Exception()

		exception..ctor(string) //(String message)

		INSN_182878B28:
		System.String[] local38 = new System.String[6]

		System.String typeName2 = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String typeName3 = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string2 = System.String.Concat(local38) //(String[] values)
		System.Exception exception2 = new System.Exception()

		exception2..ctor(string2) //(String message)



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.String GetSettingValueText()

		System.Object value = this.GetValue()

		if (value == 0)
		    return "null"
		endif
        

		[instruction error - managed method being called is null]
		return constant6



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void SetValue(System.Int32 value)
		System.Int32 1 = 1

		this.AssertValueType(1) //(SettingStorageType expectedStorageType)

		this.SetVerifiedValue()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void SetValue(System.Single value)
		System.Int32 3 = 3

		this.AssertValueType(3) //(SettingStorageType expectedStorageType)

		this.SetVerifiedValue()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void SetValue(System.Boolean value)
		System.Int32 4 = 4

		this.AssertValueType(4) //(SettingStorageType expectedStorageType)

		this.SetVerifiedValue()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void SetValue(System.Double value)
		System.Int32 2 = 2

		this.AssertValueType(2) //(SettingStorageType expectedStorageType)

		this.SetVerifiedValue()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void SetValue(System.String value)
		ulong local3 = 0

		this.AssertValueType(local3) //(SettingStorageType expectedStorageType)

		this.SetVerifiedValue(value) //(Object value)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void AssertValueType(Engine.Console.Settings.SettingStorageType expectedStorageType)
		System.Int32 local2 = expectedStorageType.value__

		if (this._StorageType != expectedStorageType)
		    System.String[] local3 = new System.String[6]

		    if ("Tried to set Setting " != 0)

		        if ("Tried to set Setting " == 0)
                    goto INSN_182877924
                endif
		    endif
            
		    local3[0] = "Tried to set Setting "
		    System.String _SettingName = this._SettingName

		    if (_SettingName == 0)
                goto INSN_1828777F6
            endif

		    if ("Tried to set Setting " == 0)
                goto INSN_182877944
            endif

		    INSN_1828777F6:
		    local3[1] = _SettingName

		    if (" of storage type " == 0)
                goto INSN_182877838
            endif

		    if (" of storage type " == 0)
                goto INSN_182877964
            endif

		    INSN_182877838:
		    local3[2] = " of storage type "
		    Engine.Console.Settings.SettingStorageType _StorageType = this._StorageType

		    System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName(_StorageType) //(SettingStorageType type)

		    if (typeName == 0)
                goto INSN_182877887
            endif

		    if (typeName == 0)
                goto INSN_182877984
            endif

		    INSN_182877887:
		    local3[3] = typeName

		    if (" to value of type " == 0)
                goto INSN_1828778C9
            endif

		    if (" to value of type " == 0)
                goto INSN_1828779A4
            endif

		    INSN_1828778C9:
		    local3[4] = " to value of type "
		endif
        
		return

		INSN_182877924:

		INSN_182877944:

		INSN_182877964:

		INSN_182877984:

		INSN_1828779A4:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void SetVerifiedValue(System.Object value)

		if (this._StoreOnDisk != False)
		    Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField

		    if (Settings._SettingManager > 0)
		        System.String _SettingName = this._SettingName
		        Engine.Console.Settings.SettingStorageType _StorageType = this._StorageType

		        Engine.Console.Settings.SettingStorageTypeExtensions.SetSettingOnDisk(_StorageType, _SettingName, value) //(SettingStorageType storageType, String settingName, Object setting)
		        return
		    endif
            
		    this._NonStoredValue = value
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	T GetValue()

		System.Object value = this.GetValue()

		if (value == 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    System.Object object = System.Convert.ChangeType(value, typeFromHandle) //(Object value, Type conversionType)

		    if (object == 0)
		    else

		        if (object == 0)
                    goto INSN_180F443C3
                endif
		    endif
            
		    return object
		    System.String[] local9 = new System.String[7]
		    local9[0] = "Tried to fetch setting "
		    local9[1] = constant24
		    local9[2] = " of type "

		    System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName()
		    local9[3] = typeName

		    if (local9.Length > 4)
                goto INSN_180F4441F
            endif
		endif
        

		if (value != 0)
            goto INSN_180F443A4
        endif
		ulong local12 = 0
		return local12

		INSN_180F443A4:

		if (local12 == 0)
            goto INSN_180F4454C
        endif
		throw new System.NullReferenceException()

		INSN_180F443C3:
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Object GetValue()

		if (this._StoreOnDisk != False)
		    Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField

		    if (Settings._SettingManager > 0)
		        Engine.Console.Settings.SettingStorageType _StorageType = this._StorageType

		        if (_StorageType != 0)

		            if (_StorageType != 0)

		                if (_StorageType != 0)

		                    if (_StorageType != 0)

		                        if (_StorageType == 1)
		                            Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField
		                            System.Object _DefaultValue = this._DefaultValue
		                            ulong local7 = 0
		                            local8 = _DefaultValue

		                            if (local7 < local9)
		                                local7 += local7
		                                local7 += 1
		                            endif
                                    
		                            local11 = _DefaultValue
		                            return constant41
		                             += constant46
		                             += 424
		                             += constant42
		                        endif
                                
		                        Engine.Console.PublicInterface.ConsoleUIHandler UI2 = Engine.Console.StunConsole.<UI>k__BackingField
		                        System.Object _DefaultValue2 = this._DefaultValue
		                        ulong local17 = 0
		                        local18 = _DefaultValue2

		                        if (local17 >= local19)
                                    goto INSN_182877DA7
                                endif
		                        local17 += local17
		                        local17 += 1

		                        INSN_182877DA7:
		                          = local17.
		                         += constant65
		                        local17 += 440
		                        local17 += constant61
		                    endif
                            
		                    Engine.Console.PublicInterface.ConsoleUIHandler UI3 = Engine.Console.StunConsole.<UI>k__BackingField
		                    System.Object _DefaultValue3 = this._DefaultValue
		                    ulong local25 = 0

		                    if (local25 >= local26)
                                goto INSN_182877E97
                            endif
		                    local25 += local25
		                    local25 += 1

		                    INSN_182877E97:
		                      = local25.
		                     += constant81
		                    local25 += 472
		                    local25 += constant77
		                endif
                        
		                Engine.Console.PublicInterface.ConsoleUIHandler UI4 = Engine.Console.StunConsole.<UI>k__BackingField
		                System.Object _DefaultValue4 = this._DefaultValue
		                ulong local32 = 0
		                local33 = _DefaultValue4

		                if (local32 >= local34)
                            goto INSN_182877F87
                        endif
		                local32 += local32
		                local32 += 1

		                INSN_182877F87:
		                  = local32.
		                return local36
		                 += constant97
		                local36 += 456
		                local36 += constant93
		            endif
                    
		            Engine.Console.PublicInterface.ConsoleUIHandler UI5 = Engine.Console.StunConsole.<UI>k__BackingField
		            System.String _SettingName = this._SettingName
		            System.Object _DefaultValue5 = this._DefaultValue
		            ulong local41 = 0

		            if (_DefaultValue5 == 0)
                        goto INSN_18287803F
                    endif

		            if (_DefaultValue5 == 0)
                        goto INSN_1828781C3
                    endif

		            INSN_18287803F:

		            if (local41 >= local42)
                        goto INSN_182878077
                    endif
		            local41 += local41
		            local41 += 1

		            INSN_182878077:
		              = local41.

		            [instruction error - managed method being called is null]
		            return local41
		            _SettingName += _SettingName
		            local41 += 488
		            local41 += constant110
		        endif
                
		        System.Object _NonStoredValue = this._NonStoredValue
		        return _NonStoredValue
		    endif
            
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    System.String string = System.String.Concat()
		    System.NotImplementedException notImplementedException = new System.NotImplementedException()

		    notImplementedException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Boolean TryParseAndSetSetting(System.String unparsedValue, System.Object& parsedValue, System.String& errorMessage)
		System.Type _RealStorageType = this._RealStorageType

		System.Boolean boolean = Engine.Console.StringParsing.TryParse(_RealStorageType, unparsedValue, parsedValue) //(Type t, String s, Object& value)

		if (boolean == False)
		    System.String[] local7 = new System.String[5]

		    if ("^rERROR>^0 Failed to parse '^y" != 0)

		        if ("^rERROR>^0 Failed to parse '^y" == 0)
                    goto INSN_1828787AB
                endif
		    endif
            
		    local7[0] = "^rERROR>^0 Failed to parse '^y"

		    if (unparsedValue == 0)
                goto INSN_182878667
            endif

		    if ("^rERROR>^0 Failed to parse '^y" == 0)
                goto INSN_1828787CB
            endif

		    INSN_182878667:
		    local7[1] = unparsedValue

		    if ("^0' to " == 0)
                goto INSN_1828786AB
            endif

		    if ("^0' to " == 0)
                goto INSN_1828787EB
            endif

		    INSN_1828786AB:
		    local7[2] = "^0' to "
		    Engine.Console.Settings.SettingStorageType _StorageType = this._StorageType

		    System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName(_StorageType) //(SettingStorageType type)

		    if (typeName == 0)
                goto INSN_1828786EE
            endif

		    if (typeName == 0)
                goto INSN_18287880B
            endif

		    INSN_1828786EE:
		    local7[3] = typeName

		    if ("." == 0)
                goto INSN_182878732
            endif

		    if ("." == 0)
                goto INSN_18287882B
            endif

		    INSN_182878732:
		    local7[4] = "."

		    System.String string = System.String.Concat(local7) //(String[] values)
		    errorMessage. = string
		else
		    errorMessage. = ""

		    this.SetVerifiedValue()
		endif
        
		return True

		INSN_1828787AB:

		INSN_1828787CB:

		INSN_1828787EB:

		INSN_18287880B:

		INSN_18287882B:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void InvokeSettingChanged()
		System.Action`1<Engine.Console.Settings.ConsoleSetting> _SettingChangedDelegate = this._SettingChangedDelegate

		if (_SettingChangedDelegate != 0)

		    _SettingChangedDelegate.Invoke(this) //(T obj)
		    return
		endif
        
		return


