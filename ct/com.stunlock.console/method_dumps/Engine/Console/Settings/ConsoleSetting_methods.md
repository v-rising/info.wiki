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
                goto INSN_1840B5A7A
            endif
		else

		    System.Type type = .GetType()

		    [instruction error - managed method being called is null]

		    if (type != 0)
                goto INSN_1840B5BE8
            endif
		endif
        
		return

		INSN_1840B5A7A:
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

		INSN_1840B5BE8:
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
                    goto INSN_1840B49E4
                endif
		    endif
            
		    local3[0] = "Tried to set Setting "
		    System.String _SettingName = this._SettingName

		    if (_SettingName == 0)
                goto INSN_1840B48B6
            endif

		    if ("Tried to set Setting " == 0)
                goto INSN_1840B4A04
            endif

		    INSN_1840B48B6:
		    local3[1] = _SettingName

		    if (" of storage type " == 0)
                goto INSN_1840B48F8
            endif

		    if (" of storage type " == 0)
                goto INSN_1840B4A24
            endif

		    INSN_1840B48F8:
		    local3[2] = " of storage type "
		    Engine.Console.Settings.SettingStorageType _StorageType = this._StorageType

		    System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName(_StorageType) //(SettingStorageType type)

		    if (typeName == 0)
                goto INSN_1840B4947
            endif

		    if (typeName == 0)
                goto INSN_1840B4A44
            endif

		    INSN_1840B4947:
		    local3[3] = typeName

		    if (" to value of type " == 0)
                goto INSN_1840B4989
            endif

		    if (" to value of type " == 0)
                goto INSN_1840B4A64
            endif

		    INSN_1840B4989:
		    local3[4] = " to value of type "
		endif
        
		return

		INSN_1840B49E4:

		INSN_1840B4A04:

		INSN_1840B4A24:

		INSN_1840B4A44:

		INSN_1840B4A64:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void SetVerifiedValue(System.Object value)

		if (constant1 == 0)
		endif
        

		if (this._StoreOnDisk == False)
            goto INSN_1840B55C5
        endif
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField

		if (Settings._SettingManager <= 0)
            goto INSN_1840B55C5
        endif
		System.String _SettingName = this._SettingName
		Engine.Console.Settings.SettingStorageType _StorageType = this._StorageType

		Engine.Console.Settings.SettingStorageTypeExtensions.SetSettingOnDisk(_StorageType, _SettingName, value) //(SettingStorageType storageType, String settingName, Object setting)
		return

		INSN_1840B55C5:
		_StorageType.value__ = value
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
                    goto INSN_1826B8D33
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
                goto INSN_1826B8D8F
            endif
		endif
        

		if (value != 0)
            goto INSN_1826B8D14
        endif
		ulong local12 = 0
		return local12

		INSN_1826B8D14:

		if (local12 == 0)
            goto INSN_1826B8EBC
        endif
		throw new System.NullReferenceException()

		INSN_1826B8D33:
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
                                    goto INSN_1840B4E67
                                endif
		                        local17 += local17
		                        local17 += 1

		                        INSN_1840B4E67:
		                          = local17.
		                         += constant65
		                        local17 += 440
		                        local17 += constant61
		                    endif
                            
		                    Engine.Console.PublicInterface.ConsoleUIHandler UI3 = Engine.Console.StunConsole.<UI>k__BackingField
		                    System.Object _DefaultValue3 = this._DefaultValue
		                    ulong local25 = 0

		                    if (local25 >= local26)
                                goto INSN_1840B4F57
                            endif
		                    local25 += local25
		                    local25 += 1

		                    INSN_1840B4F57:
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
                            goto INSN_1840B5047
                        endif
		                local32 += local32
		                local32 += 1

		                INSN_1840B5047:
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
                        goto INSN_1840B50FF
                    endif

		            if (_DefaultValue5 == 0)
                        goto INSN_1840B5283
                    endif

		            INSN_1840B50FF:

		            if (local41 >= local42)
                        goto INSN_1840B5137
                    endif
		            local41 += local41
		            local41 += 1

		            INSN_1840B5137:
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
                    goto INSN_1840B586B
                endif
		    endif
            
		    local7[0] = "^rERROR>^0 Failed to parse '^y"

		    if (unparsedValue == 0)
                goto INSN_1840B5727
            endif

		    if ("^rERROR>^0 Failed to parse '^y" == 0)
                goto INSN_1840B588B
            endif

		    INSN_1840B5727:
		    local7[1] = unparsedValue

		    if ("^0' to " == 0)
                goto INSN_1840B576B
            endif

		    if ("^0' to " == 0)
                goto INSN_1840B58AB
            endif

		    INSN_1840B576B:
		    local7[2] = "^0' to "
		    Engine.Console.Settings.SettingStorageType _StorageType = this._StorageType

		    System.String typeName = Engine.Console.Settings.SettingStorageTypeExtensions.GetTypeName(_StorageType) //(SettingStorageType type)

		    if (typeName == 0)
                goto INSN_1840B57AE
            endif

		    if (typeName == 0)
                goto INSN_1840B58CB
            endif

		    INSN_1840B57AE:
		    local7[3] = typeName

		    if ("." == 0)
                goto INSN_1840B57F2
            endif

		    if ("." == 0)
                goto INSN_1840B58EB
            endif

		    INSN_1840B57F2:
		    local7[4] = "."

		    System.String string = System.String.Concat(local7) //(String[] values)
		    errorMessage. = string
		else
		    errorMessage. = ""

		    this.SetVerifiedValue()
		endif
        
		return True

		INSN_1840B586B:

		INSN_1840B588B:

		INSN_1840B58AB:

		INSN_1840B58CB:

		INSN_1840B58EB:



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.ConsoleSetting
	System.Void InvokeSettingChanged()
		System.Action`1<Engine.Console.Settings.ConsoleSetting> _SettingChangedDelegate = this._SettingChangedDelegate

		if (_SettingChangedDelegate != 0)

		    _SettingChangedDelegate.Invoke(this) //(T obj)
		    return
		endif
        
		return


