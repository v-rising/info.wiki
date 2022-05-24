Type: SettingsBase


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Boolean get_Verbose()
		System.Boolean Verbose = this.<Verbose>k__BackingField
		return Verbose



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Boolean get_ReloadOnFileChanges()
		System.Boolean ReloadOnFileChanges = this.<ReloadOnFileChanges>k__BackingField
		return ReloadOnFileChanges



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void set_ReloadOnFileChanges(System.Boolean value)
		this.<ReloadOnFileChanges>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.String get_SettingsName()

		System.Type type = base.GetType()

		System.Reflection.Module module = type.Module
		return module
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.String get_SettingsFullName()

		System.Type type = base.GetType()

		System.Reflection.Module module = type.Module
		return module
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void .ctor()
		ulong local1 = 0
		ulong local3 = 0
		ulong local4 = 0

		this..ctor(local4, local3, local1) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void .ctor(System.String defaultFilePath, System.Boolean loadDefault, System.Boolean applyEnvironmentVariables)
		ulong local4 = 0

		this.LoadFilesFromDirectory(local4) //(String path)

		[instruction error - managed method being called is null]

		System.Type type = base.GetType()

		System.String name = type.Name
		this._DefaultFilePath = name

		System.Boolean verbose = this.Verbose

		System.Type type2 = base.GetType()

		System.String fullName = type2.FullName
		System.String _DefaultFilePath = this._DefaultFilePath

		System.String fullPath = System.IO.Path.GetFullPath(_DefaultFilePath) //(String path)

		System.String string = System.String.Concat(fullName, " - Default file Full Path: ", fullPath) //(String str0, String str1, String str2)

		UnityEngine.Debug.Log(string) //(Object message)

		if (loadDefault != False)
		    System.String _DefaultFilePath2 = this._DefaultFilePath

		    this.TryLoadJsonFile(_DefaultFilePath2, True, True) //(String path, Boolean logWarning, Boolean defaultSettings)
		endif
        

		if (applyEnvironmentVariables == False)
            goto INSN_180BCE692
        endif
		System.Int32 2 = 2

		this.LoadFromEnvironment(2) //(EnvironmentVariableTarget target)
		System.Int32 1 = 1

		this.LoadFromEnvironment(1) //(EnvironmentVariableTarget target)
		ulong local24 = 0

		this.LoadFromEnvironment(local24) //(EnvironmentVariableTarget target)

		INSN_180BCE692:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void LoadDefaultFile()
		System.String _DefaultFilePath = this._DefaultFilePath

		this.TryLoadJsonFile(_DefaultFilePath, True, True) //(String path, Boolean logWarning, Boolean defaultSettings)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void LoadFromFile(System.String filePath, System.Boolean logIfFileDoesntExist)
		ulong local3 = 0

		this.TryLoadJsonFile(filePath, logIfFileDoesntExist, local3) //(String path, Boolean logWarning, Boolean defaultSettings)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void LoadFilesFromDirectory(System.String path)



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void LoadFromEnvironment()
		System.Int32 2 = 2

		this.LoadFromEnvironment(2) //(EnvironmentVariableTarget target)
		System.Int32 1 = 1

		this.LoadFromEnvironment(1) //(EnvironmentVariableTarget target)
		ulong local4 = 0

		this.LoadFromEnvironment(local4) //(EnvironmentVariableTarget target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void LoadFromEnvironment(System.EnvironmentVariableTarget target)
		System.Int32 local2 = target.value__
		ulong local3 = 0
		ulong local4 = 0

		System.Type type = base.GetType()
		System.Int32 20 = 20

		System.Reflection.FieldInfo[] fields = type.GetFields(20) //(BindingFlags bindingAttr)
		System.Int32 length = fields.Length

		if (local3 < length)
		    System.Reflection.FieldInfo fieldInfo = fields[local3]

		    System.Type fieldType = fieldInfo.FieldType

		    System.String name = fieldInfo.Name

		    ProjectM.Shared.SettingEnvAttribute customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.Shared.SettingEnvAttribute>(fieldInfo) //(MemberInfo element)

		    if (customAttribute != 0)
		        System.String _VariableName = customAttribute._VariableName

		        System.String environmentVariable = System.Environment.GetEnvironmentVariable()

		        if (environmentVariable != 0)

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean = fieldType.Equals(typeFromHandle) //(Object obj)

		            if (boolean == False)

		                System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Boolean boolean2 = fieldType.Equals(typeFromHandle2) //(Object obj)

		                if (boolean2 == False)

		                    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    System.Boolean boolean3 = fieldType.Equals(typeFromHandle3) //(Object obj)

		                    if (boolean3 == False)

		                        System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Boolean' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                        System.Boolean boolean4 = fieldType.Equals(typeFromHandle4) //(Object obj)

		                        if (boolean4 == False)
                                    goto INSN_180BCCD6B
                                endif

		                        System.Boolean boolean5 = System.Boolean.TryParse(environmentVariable, local3) //(String value, Boolean& result)

		                        if (boolean5 == False)
                                    goto INSN_180BCCA59
                                endif
		                    else

		                        System.Boolean boolean6 = System.Single.TryParse(environmentVariable, local4) //(String s, Single& result)

		                        if (boolean6 != False)
		                        else

		                            System.Boolean boolean7 = System.Int32.TryParse(environmentVariable, local3) //(String s, Int32& result)

		                            if (boolean7 != False)
		                            else
		                                System.Object[] local41 = new System.Object[5]

		                                System.Type type2 = base.GetType()

		                                System.String fullName = type2.FullName
		                                local41[0] = fullName
		                                local41[1] = name
		                                local41[2] = constant85
		                                local41[3] = local46
		                                local41[4] = fieldType

		                                System.String string = System.String.Format("{0} - Error while parsing {1} {2} Environment Variable override {3}. Expecting {4}.", local41) //(String format, Object[] args)

		                                UnityEngine.Debug.LogError(string) //(Object message)
		                                local3 += 1
		                            endif
                                    
		                        endif
                                

		                        fieldInfo.SetValue(this, environmentVariable) //(Object obj, Object value)

		                        System.Boolean verbose = this.Verbose

		                        if (verbose == False)
                                    goto INSN_180BCCD6B
                                endif
		                        System.Object[] local52 = new System.Object[5]

		                        System.Type type3 = base.GetType()

		                        System.String fullName2 = type3.FullName
		                        local52[0] = fullName2
		                        local52[1] = name
		                        local52[2] = constant114
		                        local52[3] = local57

		                        System.Object value = fieldInfo.GetValue(this) //(Object obj)
		                        local52[4] = value

		                        System.String string2 = System.String.Format("{0} - {1} overridden by {2} Environment Variable {3} - New value: {4}", local52) //(String format, Object[] args)

		                        UnityEngine.Debug.Log(string2) //(Object message)

		                        INSN_180BCCD6B:
		                    endif
                            
		                    local3 += 1
		                endif
                        
		                return
		                throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void TryLoadJsonFile(System.String path, System.Boolean logWarning, System.Boolean defaultSettings)

		System.Boolean boolean = path.EndsWith(".json") //(String value)

		if (boolean == False)

		    System.String string = System.String.Concat(path, ".json") //(String str0, String str1)
		endif
        

		System.Boolean boolean2 = System.IO.File.Exists(path) //(String path)

		if (boolean2 == False)
            goto INSN_180BCDB25
        endif
		Newtonsoft.Json.JsonSerializerSettings jsonSerializerSettings = new Newtonsoft.Json.JsonSerializerSettings()

		jsonSerializerSettings..ctor()
		System.Int32 1 = 1

		jsonSerializerSettings.NullValueHandling = 1
		ulong local14 = 0

		jsonSerializerSettings.MissingMemberHandling = local14
		System.Int32 2 = 2

		jsonSerializerSettings.ObjectCreationHandling = 2

		System.String string2 = System.IO.File.ReadAllText(path) //(String path)

		Newtonsoft.Json.JsonConvert.PopulateObject(string2, this) //(String value, Object target)

		System.Boolean verbose = this.Verbose

		if (verbose == False)
            goto INSN_180BCDB0A
        endif
		System.String[] local20 = new System.String[7]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName == 0)
            goto INSN_180BCD923
        endif

		if (fullName == 0)
            goto INSN_180BCDBA4
        endif

		INSN_180BCD923:
		local20[0] = fullName

		if (" - Settings from file (" == 0)
            goto INSN_180BCD967
        endif

		if (" - Settings from file (" == 0)
            goto INSN_180BCDBC4
        endif

		INSN_180BCD967:
		local20[1] = " - Settings from file ("

		if (path == 0)
            goto INSN_180BCD99D
        endif

		if (" - Settings from file (" == 0)
            goto INSN_180BCDBE4
        endif

		INSN_180BCD99D:
		local20[2] = path

		if (") applied. Content: " == 0)
            goto INSN_180BCD9E1
        endif

		if (") applied. Content: " == 0)
            goto INSN_180BCDC04
        endif

		INSN_180BCD9E1:
		local20[3] = ") applied. Content: "

		if (string2 == 0)
            goto INSN_180BCDA17
        endif

		if (") applied. Content: " == 0)
            goto INSN_180BCDC24
        endif

		INSN_180BCDA17:
		local20[4] = string2

		if (" " == 0)
            goto INSN_180BCDA5B
        endif

		if (" " == 0)
            goto INSN_180BCDC44
        endif

		INSN_180BCDA5B:
		local20[5] = " "

		System.String string3 = Newtonsoft.Json.JsonConvert.SerializeObject(this) //(Object value)

		if (string3 == 0)
            goto INSN_180BCDABC
        endif

		if (string3 == 0)
            goto INSN_180BCDC64
        endif

		INSN_180BCDABC:
		local20[6] = string3

		System.String string4 = System.String.Concat(local20) //(String[] values)

		UnityEngine.Debug.Log(string4) //(Object message)

		INSN_180BCDB0A:
		return

		INSN_180BCDB25:

		if (constant92 == 0)
            goto INSN_180BCDB0A
        endif

		System.Type type2 = base.GetType()

		System.String fullName2 = type2.FullName

		System.String string5 = System.String.Concat()

		UnityEngine.Debug.LogWarning(string5) //(Object message)
		throw new System.NullReferenceException()

		INSN_180BCDBA4:

		INSN_180BCDBC4:

		INSN_180BCDBE4:

		INSN_180BCDC04:

		INSN_180BCDC24:

		INSN_180BCDC44:

		INSN_180BCDC64:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void PopulateFromJson(System.String fileContent)

		Newtonsoft.Json.JsonConvert.PopulateObject(fileContent, this) //(String value, Object target)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void OverwriteDefaultSettings()
		System.String _DefaultFilePath = this._DefaultFilePath

		this.WriteJsonFile(_DefaultFilePath) //(String path)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void SaveToPath(System.String path, System.Boolean removeDefaultValues, System.Boolean saveWholeFile)
		removeDefaultValues = saveWholeFile

		System.String string = this.ToJsonString(removeDefaultValues, removeDefaultValues) //(Boolean removeDefaultValues, Boolean saveWholeFile)

		System.Boolean verbose = this.Verbose

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		ProjectM.Shared.SettingsBase.SaveToPath(path, string, verbose, fullName) //(String path, String json, Boolean verbose, String settingsFullName)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	static System.Void SaveToPath(System.String path, System.String json, System.Boolean verbose, System.String settingsFullName)

		System.String string = path.ToLowerInvariant()

		System.Boolean boolean = string.EndsWith(".json") //(String value)

		if (boolean == False)

		    System.String string2 = System.String.Concat(path, ".json") //(String str0, String str1)
		endif
        
		System.IO.FileInfo fileInfo = new System.IO.FileInfo()

		fileInfo..ctor(path) //(String fileName)

		System.IO.DirectoryInfo directory = fileInfo.Directory

		System.Boolean exists = directory.Exists

		if (exists != False)
            goto INSN_180BCD098
        endif

		System.IO.DirectoryInfo directory2 = fileInfo.Directory

		System.String fullName = directory2.FullName

		System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(fullName) //(String path)

		INSN_180BCD098:

		System.IO.File.WriteAllText(path, json) //(String path, String contents)

		if (verbose == False)
            goto INSN_180BCD22B
        endif
		System.String[] local21 = new System.String[5]

		if (settingsFullName == 0)
            goto INSN_180BCD0E9
        endif

		if (local21 == 0)
            goto INSN_180BCD24C
        endif

		INSN_180BCD0E9:
		local21[0] = settingsFullName

		if (" - Settings saved to file (" == 0)
            goto INSN_180BCD12D
        endif

		if (" - Settings saved to file (" == 0)
            goto INSN_180BCD26C
        endif

		INSN_180BCD12D:
		local21[1] = " - Settings saved to file ("

		if (path == 0)
            goto INSN_180BCD163
        endif

		if (" - Settings saved to file (" == 0)
            goto INSN_180BCD28C
        endif

		INSN_180BCD163:
		local21[2] = path

		if ("). Content: " == 0)
            goto INSN_180BCD1A7
        endif

		if ("). Content: " == 0)
            goto INSN_180BCD2AC
        endif

		INSN_180BCD1A7:
		local21[3] = "). Content: "

		if (json == 0)
            goto INSN_180BCD1DD
        endif

		if ("). Content: " == 0)
            goto INSN_180BCD2CC
        endif

		INSN_180BCD1DD:
		local21[4] = json

		System.String string3 = System.String.Concat(local21) //(String[] values)

		UnityEngine.Debug.Log(string3) //(Object message)

		INSN_180BCD22B:
		return
		throw new System.NullReferenceException()

		INSN_180BCD24C:

		INSN_180BCD26C:

		INSN_180BCD28C:

		INSN_180BCD2AC:

		INSN_180BCD2CC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	static System.String GetJson(System.Object thing, System.Object defaultThing)
		ulong local3 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.IO.StringWriter stringWriter = new System.IO.StringWriter()

		stringWriter..ctor(stringBuilder) //(StringBuilder sb)
		Newtonsoft.Json.JsonTextWriter jsonTextWriter = new Newtonsoft.Json.JsonTextWriter()

		jsonTextWriter..ctor(stringWriter) //(TextWriter textWriter)
		System.Int32 1 = 1

		jsonTextWriter.Formatting = 1

		jsonTextWriter.WriteStartObject()

		System.Object object = ProjectM.Shared.SettingsBase.WriteChanges(jsonTextWriter, thing, defaultThing) //(JsonWriter writer, Object thing, Object defaultThing)

		jsonTextWriter.WriteEndObject()

		System.String string = stringBuilder.ToString()

		if (jsonTextWriter != 0)
		endif
        

		if (constant19 != 0)
            goto INSN_180BCC66B
        endif
		return string
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180BCC66B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	static System.Object WriteChanges(Newtonsoft.Json.JsonWriter writer, System.Object thing, System.Object defaultThing)
		. = 18446744073709551614

		System.Type type = thing.GetType()

		System.Reflection.FieldInfo[] fields = type.GetFields(20) //(BindingFlags bindingAttr)
		ulong local7 = 0

		if (local7 >= fields.Length)
            goto INSN_180BCE217
        endif
		System.Reflection.FieldInfo fieldInfo = fields[local7]

		System.Type fieldType = fieldInfo.FieldType

		System.String name = fieldInfo.Name

		if (defaultThing != 0)

		    System.Object value = fieldInfo.GetValue(defaultThing) //(Object obj)

		    System.Object value2 = fieldInfo.GetValue(thing) //(Object obj)

		    if (value == 0)

		        if (value2 != 0)
		        else

		            if (value2 != 0)

		                [instruction error - managed method being called is null]

		                if (constant27 != 0)
                            goto INSN_180BCE202
                        endif
		            endif
                    

		            System.Boolean isGenericType = fieldType.IsGenericType

		            if (isGenericType == False)
                        goto INSN_180BCE079
                    endif

		            System.Type genericTypeDefinition = fieldType.GetGenericTypeDefinition()

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'List`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean = genericTypeDefinition.Equals(typeFromHandle) //(Object obj)

		            if (boolean == False)
                        goto INSN_180BCE071
                    endif

		            System.String name2 = fieldInfo.Name

		            writer.WritePropertyName(name2) //(String name)

		            writer.WriteStartArray()

		            System.Object value3 = fieldInfo.GetValue(thing) //(Object obj)
		            ulong local21 = 0

		            if (local21 >= value3)
                        goto INSN_180BCE049
                    endif

		            System.Type type2 = value3.GetType()

		            System.Boolean isPrimitive = type2.IsPrimitive

		            if (isPrimitive == False)

		                System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Boolean boolean2 = System.Type.op_Inequality(type2, typeFromHandle2) //(Type left, Type right)

		                if (boolean2 != False)

		                    System.Boolean isEnum = type2.IsEnum

		                    if (isEnum == False)

		                        writer.WriteStartObject()

		                        System.Object object = ProjectM.Shared.SettingsBase.WriteChanges()

		                        writer.WriteEndObject()
		                        local21 += 1
		                    endwhile
                            
		                    goto INSN_180BCE2F0
                            

		                    writer.WriteValue()
		                    local21 += 1

		                    INSN_180BCE049:

		                    writer.WriteEndArray()
		                    local7 += 1
		                endwhile
                        
		                goto INSN_180BCE30E
                        

		                INSN_180BCE079:

		                System.Boolean isPrimitive2 = local21.IsPrimitive

		                if (isPrimitive2 != False)
                            goto INSN_180BCE1A2
                        endif

		                System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                [instruction error - managed method being called is null]

		                if (typeFromHandle3 == 0)
                            goto INSN_180BCE1A2
                        endif

		                [instruction error - managed method being called is null]

		                if (constant89 != 0)
                            goto INSN_180BCE1A2
                        endif

		                System.String name3 = type2.Name

		                writer.WritePropertyName(name3) //(String name)

		                writer.WriteStartObject()

		                System.Type type3 = type2.MakeArrayType()

		                if (constant80 != 0)
                            goto INSN_180BCE153
                        endif

		                INSN_180BCE153:

		                System.Type type4 = type2.MakeArrayType()

		                System.Object object2 = ProjectM.Shared.SettingsBase.WriteChanges(writer, type3, type4) //(JsonWriter writer, Object thing, Object defaultThing)

		                writer.WriteEndObject()
		                local7 += 1

		                INSN_180BCE1A2:

		                System.String name4 = type2.Name

		                writer.WritePropertyName(name4) //(String name)

		                System.Type type5 = type2.MakeArrayType()

		                writer.WriteValue(type5) //(Object value)
		            endif
                    
		            local7 += 1

		            INSN_180BCE217:

		            System.String string = local3.ToString()

		            System.String string2 = System.String.Concat("Exception when validating Settings, Exception: ", string) //(String str0, String str1)

		            UnityEngine.Debug.LogWarning(string2) //(Object message)
		            return constant127
		            throw new System.NullReferenceException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_180BCE2F0:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_180BCE30E:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.Void WriteJsonFile(System.String path)
		System.IO.FileInfo fileInfo = new System.IO.FileInfo()

		fileInfo..ctor(path) //(String fileName)

		System.IO.DirectoryInfo directory = fileInfo.Directory

		System.Boolean exists = directory.Exists

		if (exists == False)

		    System.IO.DirectoryInfo directory2 = fileInfo.Directory

		    System.String fullName = directory2.FullName

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(fullName) //(String path)
		endif
        
		System.Int32 1 = 1

		System.String string = Newtonsoft.Json.JsonConvert.SerializeObject(this, 1) //(Object value, Formatting formatting)

		System.IO.File.WriteAllText(path, string) //(String path, String contents)

		System.Boolean verbose = this.Verbose

		if (verbose == False)
            goto INSN_180BCE4C5
        endif

		System.Type type = base.GetType()

		System.String fullName2 = type.FullName

		System.String string2 = System.String.Concat(fullName2, " - Settings saved to file (", path, ").") //(String str0, String str1, String str2, String str3)

		UnityEngine.Debug.Log(string2) //(Object message)

		INSN_180BCE4C5:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.String ToJsonString(ProjectM.Shared.SettingsBase/JsonStringMode mode, Newtonsoft.Json.DefaultValueHandling defaultValueHandling)
		System.Int32 local3 = defaultValueHandling.value__
		System.Int32 local4 = mode.value__
		ulong local5 = 0

		System.Type type = base.GetType()

		System.Object object = System.Activator.CreateInstance(type) //(Type type)

		if (object == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local10 = 0

		    if (object == 0)
                goto INSN_180BCD6F8
            endif
		endif
        
		System.String _DefaultFilePath = this._DefaultFilePath
		object. = _DefaultFilePath
		  = object.

		object.TryLoadJsonFile(_DefaultFilePath, True, True) //(String path, Boolean logWarning, Boolean defaultSettings)

		System.String json = ProjectM.Shared.SettingsBase.GetJson(this, object) //(Object thing, Object defaultThing)
		return json

		if (constant17 != 1)
            goto INSN_180BCD651
        endif
		Newtonsoft.Json.JsonSerializerSettings jsonSerializerSettings = new Newtonsoft.Json.JsonSerializerSettings()

		jsonSerializerSettings..ctor()

		jsonSerializerSettings.set_DefaultValueHandling()
		System.Int32 1 = 1

		jsonSerializerSettings.NullValueHandling = 1
		System.Int32 1 = 1

		jsonSerializerSettings.Formatting = 1

		System.String string = Newtonsoft.Json.JsonConvert.SerializeObject()
		throw new System.NullReferenceException()

		INSN_180BCD6F8:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.String FullJsonHash(System.String& jsonString)
		Newtonsoft.Json.JsonSerializerSettings jsonSerializerSettings = new Newtonsoft.Json.JsonSerializerSettings()

		jsonSerializerSettings..ctor()
		ulong local5 = 0

		jsonSerializerSettings.DefaultValueHandling = local5
		System.Int32 1 = 1

		jsonSerializerSettings.NullValueHandling = 1
		System.Int32 1 = 1

		jsonSerializerSettings.Formatting = 1

		System.String string = Newtonsoft.Json.JsonConvert.SerializeObject(this, jsonSerializerSettings) //(Object value, JsonSerializerSettings settings)
		jsonString. = string

		System.String string2 = this.ComputeSha256Hash()
		return string2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.String ComputeSha256Hash(System.String rawString)
		ulong local3 = 0
		ulong local4 = 0

		System.Security.Cryptography.SHA256 sHA256 = System.Security.Cryptography.SHA256.Create()
		ulong local6 = 0

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		System.Byte[] bytes = uTF8.GetBytes(rawString) //(String s)

		System.Byte[] byteArray = sHA256.ComputeHash(bytes) //(Byte[] buffer)
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		if (local3 < byteArray.Length)
		    local3 += 32
		    local3 += byteArray

		    System.String string = local3.ToString("x2") //(String format)

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(string) //(String value)
		    local3 += 1
		endwhile
        
		goto INSN_180BCC3B7
        

		System.String string2 = stringBuilder.ToString()

		if (sHA256 == 0)
            goto INSN_180BCC381
        endif

		INSN_180BCC381:

		if (local18 != 0)
            goto INSN_180BCC3C7
        endif
		return string2
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180BCC3B7:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180BCC3C7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	System.String ToJsonString(System.Boolean removeDefaultValues, System.Boolean saveWholeFile)
		ulong local3 = 0

		System.Type type = base.GetType()

		System.Object object = System.Activator.CreateInstance(type) //(Type type)

		if (object == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local8 = 0

		    if (object == 0)
                goto INSN_180BCD549
            endif
		endif
        
		System.String _DefaultFilePath = this._DefaultFilePath
		object. = _DefaultFilePath
		  = object.

		object.TryLoadJsonFile(_DefaultFilePath, True, True) //(String path, Boolean logWarning, Boolean defaultSettings)

		if (saveWholeFile != False)
            goto INSN_180BCD4C7
        endif

		System.String json = ProjectM.Shared.SettingsBase.GetJson(this, object) //(Object thing, Object defaultThing)
		return json

		INSN_180BCD4C7:
		Newtonsoft.Json.JsonSerializerSettings jsonSerializerSettings = new Newtonsoft.Json.JsonSerializerSettings()

		jsonSerializerSettings..ctor()
		System.Int32 1 = 1

		jsonSerializerSettings.DefaultValueHandling = 1
		System.Int32 1 = 1

		jsonSerializerSettings.NullValueHandling = 1
		System.Int32 1 = 1

		jsonSerializerSettings.Formatting = 1

		System.String string = Newtonsoft.Json.JsonConvert.SerializeObject()
		throw new System.NullReferenceException()

		INSN_180BCD549:


