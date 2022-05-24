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
            goto INSN_1822B2502
        endif
		System.Int32 2 = 2

		this.LoadFromEnvironment(2) //(EnvironmentVariableTarget target)
		System.Int32 1 = 1

		this.LoadFromEnvironment(1) //(EnvironmentVariableTarget target)
		ulong local24 = 0

		this.LoadFromEnvironment(local24) //(EnvironmentVariableTarget target)

		INSN_1822B2502:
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
                                    goto INSN_1822B0BDB
                                endif

		                        System.Boolean boolean5 = System.Boolean.TryParse(environmentVariable, local3) //(String value, Boolean& result)

		                        if (boolean5 == False)
                                    goto INSN_1822B08C9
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
                                    goto INSN_1822B0BDB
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

		                        INSN_1822B0BDB:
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
            goto INSN_1822B1995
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
            goto INSN_1822B197A
        endif
		System.String[] local20 = new System.String[7]

		System.Type type = base.GetType()

		System.String fullName = type.FullName

		if (fullName == 0)
            goto INSN_1822B1793
        endif

		if (fullName == 0)
            goto INSN_1822B1A14
        endif

		INSN_1822B1793:
		local20[0] = fullName

		if (" - Settings from file (" == 0)
            goto INSN_1822B17D7
        endif

		if (" - Settings from file (" == 0)
            goto INSN_1822B1A34
        endif

		INSN_1822B17D7:
		local20[1] = " - Settings from file ("

		if (path == 0)
            goto INSN_1822B180D
        endif

		if (" - Settings from file (" == 0)
            goto INSN_1822B1A54
        endif

		INSN_1822B180D:
		local20[2] = path

		if (") applied. Content: " == 0)
            goto INSN_1822B1851
        endif

		if (") applied. Content: " == 0)
            goto INSN_1822B1A74
        endif

		INSN_1822B1851:
		local20[3] = ") applied. Content: "

		if (string2 == 0)
            goto INSN_1822B1887
        endif

		if (") applied. Content: " == 0)
            goto INSN_1822B1A94
        endif

		INSN_1822B1887:
		local20[4] = string2

		if (" " == 0)
            goto INSN_1822B18CB
        endif

		if (" " == 0)
            goto INSN_1822B1AB4
        endif

		INSN_1822B18CB:
		local20[5] = " "

		System.String string3 = Newtonsoft.Json.JsonConvert.SerializeObject(this) //(Object value)

		if (string3 == 0)
            goto INSN_1822B192C
        endif

		if (string3 == 0)
            goto INSN_1822B1AD4
        endif

		INSN_1822B192C:
		local20[6] = string3

		System.String string4 = System.String.Concat(local20) //(String[] values)

		UnityEngine.Debug.Log(string4) //(Object message)

		INSN_1822B197A:
		return

		INSN_1822B1995:

		if (constant92 == 0)
            goto INSN_1822B197A
        endif

		System.Type type2 = base.GetType()

		System.String fullName2 = type2.FullName

		System.String string5 = System.String.Concat()

		UnityEngine.Debug.LogWarning(string5) //(Object message)
		throw new System.NullReferenceException()

		INSN_1822B1A14:

		INSN_1822B1A34:

		INSN_1822B1A54:

		INSN_1822B1A74:

		INSN_1822B1A94:

		INSN_1822B1AB4:

		INSN_1822B1AD4:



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
            goto INSN_1822B0F08
        endif

		System.IO.DirectoryInfo directory2 = fileInfo.Directory

		System.String fullName = directory2.FullName

		System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(fullName) //(String path)

		INSN_1822B0F08:

		System.IO.File.WriteAllText(path, json) //(String path, String contents)

		if (verbose == False)
            goto INSN_1822B109B
        endif
		System.String[] local21 = new System.String[5]

		if (settingsFullName == 0)
            goto INSN_1822B0F59
        endif

		if (local21 == 0)
            goto INSN_1822B10BC
        endif

		INSN_1822B0F59:
		local21[0] = settingsFullName

		if (" - Settings saved to file (" == 0)
            goto INSN_1822B0F9D
        endif

		if (" - Settings saved to file (" == 0)
            goto INSN_1822B10DC
        endif

		INSN_1822B0F9D:
		local21[1] = " - Settings saved to file ("

		if (path == 0)
            goto INSN_1822B0FD3
        endif

		if (" - Settings saved to file (" == 0)
            goto INSN_1822B10FC
        endif

		INSN_1822B0FD3:
		local21[2] = path

		if ("). Content: " == 0)
            goto INSN_1822B1017
        endif

		if ("). Content: " == 0)
            goto INSN_1822B111C
        endif

		INSN_1822B1017:
		local21[3] = "). Content: "

		if (json == 0)
            goto INSN_1822B104D
        endif

		if ("). Content: " == 0)
            goto INSN_1822B113C
        endif

		INSN_1822B104D:
		local21[4] = json

		System.String string3 = System.String.Concat(local21) //(String[] values)

		UnityEngine.Debug.Log(string3) //(Object message)

		INSN_1822B109B:
		return
		throw new System.NullReferenceException()

		INSN_1822B10BC:

		INSN_1822B10DC:

		INSN_1822B10FC:

		INSN_1822B111C:

		INSN_1822B113C:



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
            goto INSN_1822B04DB
        endif
		return string
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1822B04DB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.SettingsBase
	static System.Object WriteChanges(Newtonsoft.Json.JsonWriter writer, System.Object thing, System.Object defaultThing)
		. = 18446744073709551614

		System.Type type = thing.GetType()

		System.Reflection.FieldInfo[] fields = type.GetFields(20) //(BindingFlags bindingAttr)
		ulong local7 = 0

		if (local7 >= fields.Length)
            goto INSN_1822B2087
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
                            goto INSN_1822B2072
                        endif
		            endif
                    

		            System.Boolean isGenericType = fieldType.IsGenericType

		            if (isGenericType == False)
                        goto INSN_1822B1EE9
                    endif

		            System.Type genericTypeDefinition = fieldType.GetGenericTypeDefinition()

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'List`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean = genericTypeDefinition.Equals(typeFromHandle) //(Object obj)

		            if (boolean == False)
                        goto INSN_1822B1EE1
                    endif

		            System.String name2 = fieldInfo.Name

		            writer.WritePropertyName(name2) //(String name)

		            writer.WriteStartArray()

		            System.Object value3 = fieldInfo.GetValue(thing) //(Object obj)
		            ulong local21 = 0

		            if (local21 >= value3)
                        goto INSN_1822B1EB9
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
                            
		                    goto INSN_1822B2160
                            

		                    writer.WriteValue()
		                    local21 += 1

		                    INSN_1822B1EB9:

		                    writer.WriteEndArray()
		                    local7 += 1
		                endwhile
                        
		                goto INSN_1822B217E
                        

		                INSN_1822B1EE9:

		                System.Boolean isPrimitive2 = local21.IsPrimitive

		                if (isPrimitive2 != False)
                            goto INSN_1822B2012
                        endif

		                System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                [instruction error - managed method being called is null]

		                if (typeFromHandle3 == 0)
                            goto INSN_1822B2012
                        endif

		                [instruction error - managed method being called is null]

		                if (constant89 != 0)
                            goto INSN_1822B2012
                        endif

		                System.String name3 = type2.Name

		                writer.WritePropertyName(name3) //(String name)

		                writer.WriteStartObject()

		                System.Type type3 = type2.MakeArrayType()

		                if (constant80 != 0)
                            goto INSN_1822B1FC3
                        endif

		                INSN_1822B1FC3:

		                System.Type type4 = type2.MakeArrayType()

		                System.Object object2 = ProjectM.Shared.SettingsBase.WriteChanges(writer, type3, type4) //(JsonWriter writer, Object thing, Object defaultThing)

		                writer.WriteEndObject()
		                local7 += 1

		                INSN_1822B2012:

		                System.String name4 = type2.Name

		                writer.WritePropertyName(name4) //(String name)

		                System.Type type5 = type2.MakeArrayType()

		                writer.WriteValue(type5) //(Object value)
		            endif
                    
		            local7 += 1

		            INSN_1822B2087:

		            System.String string = local3.ToString()

		            System.String string2 = System.String.Concat("Exception when validating Settings, Exception: ", string) //(String str0, String str1)

		            UnityEngine.Debug.LogWarning(string2) //(Object message)
		            return constant127
		            throw new System.NullReferenceException()
		            throw new System.IndexOutOfRangeException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1822B2160:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1822B217E:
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
            goto INSN_1822B2335
        endif

		System.Type type = base.GetType()

		System.String fullName2 = type.FullName

		System.String string2 = System.String.Concat(fullName2, " - Settings saved to file (", path, ").") //(String str0, String str1, String str2, String str3)

		UnityEngine.Debug.Log(string2) //(Object message)

		INSN_1822B2335:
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
                goto INSN_1822B1568
            endif
		endif
        
		System.String _DefaultFilePath = this._DefaultFilePath
		object. = _DefaultFilePath
		  = object.

		object.TryLoadJsonFile(_DefaultFilePath, True, True) //(String path, Boolean logWarning, Boolean defaultSettings)

		System.String json = ProjectM.Shared.SettingsBase.GetJson(this, object) //(Object thing, Object defaultThing)
		return json

		if (constant17 != 1)
            goto INSN_1822B14C1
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

		INSN_1822B1568:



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
        
		goto INSN_1822B0227
        

		System.String string2 = stringBuilder.ToString()

		if (sHA256 == 0)
            goto INSN_1822B01F1
        endif

		INSN_1822B01F1:

		if (local18 != 0)
            goto INSN_1822B0237
        endif
		return string2
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1822B0227:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1822B0237:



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
                goto INSN_1822B13B9
            endif
		endif
        
		System.String _DefaultFilePath = this._DefaultFilePath
		object. = _DefaultFilePath
		  = object.

		object.TryLoadJsonFile(_DefaultFilePath, True, True) //(String path, Boolean logWarning, Boolean defaultSettings)

		if (saveWholeFile != False)
            goto INSN_1822B1337
        endif

		System.String json = ProjectM.Shared.SettingsBase.GetJson(this, object) //(Object thing, Object defaultThing)
		return json

		INSN_1822B1337:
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

		INSN_1822B13B9:


