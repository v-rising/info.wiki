Type: DefaultSettingManager


	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.String,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.String>()

		dictionary..ctor()
		this._Settings = dictionary

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Boolean LoadSettings()
		. = 18446744073709551614
		this._Loaded = True
		System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField

		System.String string = System.IO.Path.Combine(ConsoleDataFolder, "ConsoleSettings.cfg") //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean != False)
		    System.IO.StreamReader streamReader = new System.IO.StreamReader()

		    streamReader..ctor(string) //(String path)

		    System.Boolean endOfStream = streamReader.EndOfStream

		    if (endOfStream != False)
                goto INSN_183DE17AC
            endif

		    System.String string2 = streamReader.ReadLine()
		    System.Int64 local12 = 58

		    System.Int32 int32 = string2.IndexOf(local12) //(Char value)

		    if (int32 != -1)
		        ulong local16 = 0

		        System.String string3 = string2.Substring(local16, int32) //(Int32 startIndex, Int32 length)
		        System.Int32 local18 = int32 + 1

		        System.String string4 = string2.Substring(local18) //(Int32 startIndex)
		        System.Collections.Generic.Dictionary`2<System.String,System.String> _Settings = this._Settings
		        throw new System.NullReferenceException()
		    endwhile
            
		    goto INSN_183DE1808
            

		    .Add("ERROR> Failed to read setting ^y", string2, "^0.") //(TKey , TValue )

		    Engine.Console.StunConsole.Write()

		    INSN_183DE17AC:
		      = local22.

		    local22.Clear()
		else
		    System.Int64 local25 = 1
		endif
        
		return local25
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183DE1808:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Boolean SaveSettings()
		ulong local2 = 0
		ulong local3 = 0
		System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField

		System.String string = System.IO.Path.Combine(ConsoleDataFolder, "ConsoleSettings.cfg") //(String path1, String path2)
		System.IO.StreamWriter streamWriter = new System.IO.StreamWriter()
		ulong local9 = 0

		streamWriter..ctor(string, local9) //(String path, Boolean append)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _Settings = this._Settings

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.String string2 = System.String.Concat()

		    streamWriter.WriteLine(string2) //(String value)
		endif
        

		.Dispose()

		if (constant47 != 0)
            goto INSN_183DE1ADE
        endif

		streamWriter.Flush()
		 += 440
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int64 local18 = 1
		return local18
		throw new System.NullReferenceException()

		INSN_183DE1ADE:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Void SetBooleanSetting(System.String optionName, System.Boolean value)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _Settings = this._Settings

		System.String string = .ToString()
		throw new System.NullReferenceException()

		System.Boolean boolean = this.SaveSettings()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Void SetFloatSetting(System.String optionName, System.Single value)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _Settings = this._Settings

		System.String string = .ToString()
		throw new System.NullReferenceException()

		System.Boolean boolean = this.SaveSettings()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Void SetIntegerSetting(System.String optionName, System.Int32 value)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _Settings = this._Settings

		System.String string = .ToString()
		throw new System.NullReferenceException()

		System.Boolean boolean = this.SaveSettings()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Void SetDoubleSetting(System.String optionName, System.Double value)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _Settings = this._Settings

		System.String string = .ToString()
		throw new System.NullReferenceException()

		System.Boolean boolean = this.SaveSettings()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Void SetStringSetting(System.String optionName, System.String value)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _Settings = this._Settings

		System.String string = value.ToString()
		throw new System.NullReferenceException()

		System.Boolean boolean = this.SaveSettings()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Boolean GetBooleanSetting(System.String optionName, System.Boolean defaultValue)

		System.Boolean setting = this.GetSetting<System.Boolean>(optionName, defaultValue) //(String optionName, SettingType defaultValue)
		return setting



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Single GetFloatSetting(System.String optionName, System.Single defaultValue)

		if (constant1 == 0)
		endif
        

		System.Single setting = this.GetSetting<System.Single>(optionName, null) //(String optionName, SettingType defaultValue)
		return setting



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Int32 GetIntegerSetting(System.String optionName, System.Int32 defaultValue)

		System.Int32 setting = this.GetSetting<System.Int32>(optionName, defaultValue) //(String optionName, SettingType defaultValue)
		return setting



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.Double GetDoubleSetting(System.String optionName, System.Double defaultValue)

		System.Double setting = this.GetSetting<System.Double>(optionName, null) //(String optionName, SettingType defaultValue)
		return setting



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	System.String GetStringSetting(System.String optionName, System.String defaultValue)

		System.String setting = this.GetSetting<System.String>(optionName, defaultValue) //(String optionName, SettingType defaultValue)
		return setting



	Generated Pseudocode:

	Declaring Type: Engine.Console.Settings.DefaultSettingManager
	SettingType GetSetting(System.String optionName, SettingType defaultValue)

		if (this._Loaded == False)

		    System.Boolean boolean = this.LoadSettings()
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,System.String> _Settings = this._Settings

		System.Boolean boolean2 = _Settings.TryGetValue()

		if (boolean2 == False)
            goto INSN_180F50D2E
        endif

		if (boolean2 == False)
            goto INSN_180F50D2E
        endif
		return local4

		INSN_180F50D2E:
		throw new System.NullReferenceException()


