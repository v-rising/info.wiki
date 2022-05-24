Type: DevLocalization


	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void .ctor(StunLocalization.LocalizationSettings settings)
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list..ctor()
		this.LocalizationTree = list
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.Guid,System.String>()

		dictionary..ctor()
		this.GuidToPath = dictionary
		System.Collections.Generic.List`1<StunLocalization.LocalizationTag> list2 = new System.Collections.Generic.List`1<StunLocalization.LocalizationTag>()

		list2..ctor()
		this._Tags = list2

		base..ctor()
		System.Action`1<System.String> onLog = settings.OnLog
		this._Settings = constant18
		System.String defaultLanguage = settings.DefaultLanguage
		this._Settings = onLog
		this._Settings = defaultLanguage



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	static StunLocalization.DevLocalization Load(StunLocalization.LocalizationSettings settings, System.String fileName, System.Boolean enableFileWatcher)
		System.String defaultLanguage = settings.DefaultLanguage
		. = constant13

		[instruction error - managed method being called is null]

		if (Path != 0)
		    System.String defaultLanguage2 = settings.DefaultLanguage

		    System.String string = System.IO.Path.Combine()
		endif
        
		StunLocalization.DevLocalization devLocalization = new StunLocalization.DevLocalization()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list..ctor()
		devLocalization.LocalizationTree = list
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.Guid,System.String>()

		dictionary..ctor()
		devLocalization.GuidToPath = dictionary
		System.Collections.Generic.List`1<StunLocalization.LocalizationTag> list2 = new System.Collections.Generic.List`1<StunLocalization.LocalizationTag>()

		list2..ctor()
		devLocalization._Tags = list2

		devLocalization..ctor()
		System.Action`1<System.String> onLog = settings.OnLog
		devLocalization._Settings = constant39
		System.String defaultLanguage3 = settings.DefaultLanguage
		devLocalization._Settings = onLog
		devLocalization._Settings = defaultLanguage3

		System.String string2 = System.String.Concat(fileName, ".json") //(String str0, String str1)

		devLocalization._LoadJson(string2) //(String fileName)
		return devLocalization



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void LoadLocalization(System.String fileName, System.Boolean removePreviousEntries)

		if (removePreviousEntries != False)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		    list..ctor()
		    this.LocalizationTree = list
		endif
        

		System.String string = System.String.Concat(fileName, ".json") //(String str0, String str1)

		this._LoadJson(string) //(String fileName)
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void _LoadXML(System.IO.Stream stream)
		ulong local2 = 0
		ulong local3 = 0

		System.Xml.XmlReader xmlReader = System.Xml.XmlReader.Create(stream) //(Stream input)

		System.Boolean boolean = xmlReader.Read()

		if (boolean != False)

		    System.Boolean isStartElement = xmlReader.IsStartElement()

		    if (isStartElement != False)

		        System.String name = xmlReader.Name

		        if (name != 0)

		            System.Boolean boolean2 = System.String.Equals(name, "Localization") //(String a, String b)

		            if (boolean2 == False)
                        goto INSN_182000450
                    endif

		            System.String item = xmlReader.Item

		            System.Int32 int32 = System.Int32.Parse(item) //(String s)

		            INSN_182000450:

		            System.Boolean boolean3 = System.String.Equals(name, "Tag") //(String a, String b)

		            if (boolean3 == False)
                        goto INSN_1820004BA
                    endif

		            System.String item2 = xmlReader.Item

		            System.String item3 = xmlReader.Item

		            StunLocalization.LocalizationTag localizationTag = xmlReader.AddTag()

		            INSN_1820004BA:

		            [instruction error - managed method being called is null]

		            if (localizationTag == 0)
                        goto INSN_18200059A
                    endif

		            System.String item4 = xmlReader.Item
		            ulong local21 = 0
		            System.String[] local22 = new System.String[local21]

		            System.String item5 = xmlReader.Item
		            System.Char[] local24 = new System.Char[1]
		            local24[0] = 44
		            ulong local25 = 0

		            System.String[] stringArray = item5.Split()

		            StunLocalization.LocalizationTreeNode localizationTreeNode = this.AddNode(item4, stringArray, local25) //(String path, String[] tags, Guid guid)

		            INSN_18200059A:

		            System.Boolean boolean4 = System.String.Equals(item5, "Element") //(String a, String b)

		            if (boolean4 != False)

		                System.String item6 = xmlReader.Item

		                System.String item7 = xmlReader.Item

		                System.String item8 = xmlReader.Item

		                System.String item9 = xmlReader.Item

		                System.Boolean boolean5 = System.Int32.TryParse(item9, local3) //(String s, Int32& result)

		                System.String item10 = xmlReader.Item

		                System.Boolean boolean6 = System.Boolean.TryParse()

		                System.String item11 = xmlReader.Item

		                System.Boolean boolean7 = System.Boolean.TryParse()

		                System.String item12 = xmlReader.Item
		                System.Guid empty = System.Guid.Empty

		                System.Boolean boolean8 = System.Guid.TryParse(item12, empty) //(String input, Guid& result)

		                if (boolean8 != False)
                            goto INSN_18200075C
                        endif

		                System.Guid guid = System.Guid.NewGuid()

		                INSN_18200075C:
		                ulong local50 = 0
		                System.String[] local51 = new System.String[local50]

		                System.String item13 = xmlReader.Item
		                System.Char[] local53 = new System.Char[1]
		                local53[0] = item4
		                System.Int32 1 = 1

		                System.String[] stringArray2 = item13.Split(local53, 1) //(Char[] separator, StringSplitOptions options)

		                System.String item14 = xmlReader.Item

		                System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(item14) //(String value)

		                if (isNullOrEmpty != False)
                            goto INSN_18200087C
                        endif
		                ulong local60 = 0

		                System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		                System.DateTime dateTime = System.DateTime.ParseExact(item14, "yyyy-MM-dd HH:mm:ss,fff", invariantCulture) //(String s, String format, IFormatProvider provider)

		                item14..ctor(dateTime) //(T value)
		                ulong local64 = 0

		                INSN_18200087C:

		                StunLocalization.LocalizationTreeNode localizationTreeNode2 = this.AddKey()
		            endif
                    

		            xmlReader.Close()
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void _LoadJson(System.String fileName)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = System.IO.File.Exists(fileName) //(String path)

		if (boolean == False)

		    System.IO.FileStream fileStream = System.IO.File.Create(fileName) //(String path)

		    fileStream.Close()
		endif
        
		System.IO.StreamReader streamReader = new System.IO.StreamReader()

		streamReader..ctor(fileName) //(String path)

		System.String string = streamReader.ReadToEnd()

		StunLocalization.DevLocalization/JsonStructure jsonStructure = Newtonsoft.Json.JsonConvert.DeserializeObject<StunLocalization.DevLocalization/JsonStructure>(string) //(String value)

		if (jsonStructure == 0)
            goto INSN_182000118
        endif
		System.Collections.Generic.List`1<StunLocalization.DevLocalization/JsonStructure/JsonTag> tags = jsonStructure.Tags

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_181FFFD88
        endif
		  = local3.
		  = local3.

		StunLocalization.LocalizationTag localizationTag = .AddTag()

		INSN_181FFFD88:
		local4 += 1
		ulong local19 = 0

		.Dispose()

		if (constant45 != 0)
            goto INSN_18200016D
        endif

		if (local4 == 0)
            goto INSN_181FFFDF6
        endif
		System.Int32 -1 = 4294967295

		INSN_181FFFDF6:
		System.Collections.Generic.List`1<StunLocalization.DevLocalization/JsonStructure/JsonFolder> folders = jsonStructure.Folders

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_181FFFEC9
        endif
		  = local3.
		  = local3.

		System.String[] stringArray = .ToArray()
		ulong local26 = 0

		StunLocalization.LocalizationTreeNode localizationTreeNode = .AddNode()

		INSN_181FFFEC9:
		local20 += 1
		ulong local29 = 0

		.Dispose()

		if (constant65 != 0)
            goto INSN_182000183
        endif

		if (local20 == 0)
            goto INSN_181FFFF32
        endif
		System.Int32 local30 = local20 - 1

		INSN_181FFFF32:
		System.Collections.Generic.List`1<StunLocalization.DevLocalization/JsonStructure/JsonNode> nodes = jsonStructure.Nodes

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_182000095
        endif
		  = local3.
		  = local3.
		ulong local35 = 0

		..ctor()
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		  = local3.

		System.String[] stringArray2 = .ToArray()
		  = local3.

		StunLocalization.LocalizationTreeNode localizationTreeNode2 = .AddKey()

		INSN_182000095:
		local30 += 1

		.Dispose()

		if (local35 != 0)
            goto INSN_182000199
        endif

		if (local30 == 0)
            goto INSN_1820000EF
        endif
		System.Int32 local41 = local30 - 1
		local30 = local41
		if ( == 326) local30 = local41

		INSN_1820000EF:

		streamReader.Close()

		INSN_182000118:

		if (streamReader == 0)
            goto INSN_18200013D
        endif

		INSN_18200013D:

		if (local35 != 0)
            goto INSN_1820001C7
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18200016D:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182000183:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182000199:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1820001C7:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void Save(System.Boolean callbacks)
		System.String defaultLanguage = this._Settings.DefaultLanguage
		System.String localizationPath = this._Settings.LocalizationPath

		System.String string = System.String.Concat(localizationPath, defaultLanguage) //(String str0, String str1)
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree

		this.SortNodes(localizationTree) //(List`1 nodes)

		System.String string2 = System.String.Concat(string, ".json") //(String str0, String str1)

		this._SaveJson(string2) //(String filePath)
		  = string2.

		System.String string3 = System.String.Concat("Failed to save localization! Try again! Exception: ", string2) //(String str0, String str1)

		.LogError(string3) //(String error)

		if (constant9 != 0)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void _SaveXML(System.String filePath)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> leafsSortedByKey = this.GetLeafsSortedByKey()
		System.Xml.XmlWriterSettings xmlWriterSettings = new System.Xml.XmlWriterSettings()

		xmlWriterSettings..ctor()

		xmlWriterSettings.Indent = True
		ulong local10 = 0

		xmlWriterSettings.NewLineOnAttributes = local10
		System.IO.FileStream fileStream = new System.IO.FileStream()
		System.Int32 2 = 2

		fileStream..ctor(filePath, 2) //(String path, FileMode mode)

		System.Xml.XmlWriter xmlWriter = System.Xml.XmlWriter.Create(fileStream, xmlWriterSettings) //(Stream output, XmlWriterSettings settings)

		xmlWriter.WriteStartDocument()

		xmlWriter.WriteStartElement("Localization") //(String localName)

		System.String string = .ToString()

		xmlWriter.WriteAttributeString("Version", string) //(String localName, String value)
		System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags = this._Tags

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    xmlWriter.WriteStartElement("Tag") //(String localName)

		    xmlWriter.WriteAttributeString()

		    xmlWriter.WriteAttributeString()

		    xmlWriter.WriteEndElement()
		endif
        
		local2 += 1

		.Dispose()

		if (constant60 != 0)
            goto INSN_182001B23
        endif

		if (local2 == 0)
            goto INSN_182001571
        endif
		System.Int32 -1 = 4294967295

		INSN_182001571:

		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> folders = .GetFolders()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_182001669
        endif

		xmlWriter.WriteStartElement("Folder") //(String localName)

		System.String path = local3.Path

		xmlWriter.WriteAttributeString("Path", path) //(String localName, String value)
		  = local3.

		System.String[] stringArray = xmlWriter.ToArray()

		System.String string2 = System.String.Join(",", stringArray) //(String separator, String[] value)

		xmlWriter.WriteAttributeString("Tags", string2) //(String localName, String value)

		xmlWriter.WriteEndElement()

		INSN_182001669:
		local29 += 1

		.Dispose()

		if (constant85 != 0)
            goto INSN_182001B3E
        endif

		if (local29 == 0)
            goto INSN_1820016D1
        endif
		System.Int32 local44 = local29 - 1

		INSN_1820016D1:

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_18200195F
        endif

		if ( == 0)
            goto INSN_182001760
        endif

		System.String text = local3.Text

		System.String string3 = .ReplaceOldColorCodes(text) //(String input)

		local3.Text = string3

		INSN_182001760:
		  = local3.
		  = local3.
		  = local3.
		  = local3.

		xmlWriter.WriteStartElement("Element") //(String localName)

		System.String string4 = .ToString()

		xmlWriter.WriteAttributeString("Guid", string4) //(String localName, String value)

		xmlWriter.WriteAttributeString()

		xmlWriter.WriteAttributeString("Content", local3) //(String localName, String value)

		xmlWriter.WriteAttributeString()

		System.String string5 = .ToString()

		xmlWriter.WriteAttributeString("TState", string5) //(String localName, String value)

		System.String string6 = .ToString()

		xmlWriter.WriteAttributeString("ForceEnglish", string6) //(String localName, String value)

		System.String string7 = .ToString()

		xmlWriter.WriteAttributeString("Transliterate", string7) //(String localName, String value)
		  = local3.

		System.String[] stringArray2 = xmlWriter.ToArray()

		System.String string8 = System.String.Join(",", stringArray2) //(String separator, String[] value)

		xmlWriter.WriteAttributeString("Tags", string8) //(String localName, String value)

		if ( == 0)
            goto INSN_182001947
        endif

		System.DateTime value = .Value

		System.String string9 = .ToString("yyyy-MM-dd HH:mm:ss,fff") //(String format)

		System.DateTime value2 = .Value

		System.String string10 = .ToString("yyyy-MM-dd HH:mm:ss,fff") //(String format)

		xmlWriter.WriteAttributeString("TimeModified", string10) //(String localName, String value)

		INSN_182001947:

		xmlWriter.WriteEndElement()

		INSN_18200195F:
		local44 += 1

		.Dispose()

		if (constant131 != 0)
            goto INSN_182001B5E
        endif

		if (local44 == 0)
            goto INSN_1820019C2
        endif
		System.Int32 local83 = local44 - 1
		local44 = local83
		if ( == 668) local44 = local83

		INSN_1820019C2:

		xmlWriter.WriteEndElement()

		xmlWriter.WriteEndDocument()

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_182001A5F
        endif
		ulong local88 = 0

		local3.SetIsModified(local88) //(Boolean modified)

		INSN_182001A5F:
		local44 += 1

		.Dispose()

		if (constant150 != 0)
            goto INSN_182001B6F
        endif

		if (local44 == 0)
            goto INSN_182001AB6
        endif
		System.Int32 local90 = local44 - 1
		local44 = local90
		if ( == 733) local44 = local90

		INSN_182001AB6:

		xmlWriter.Close()

		if (xmlWriter == 0)
            goto INSN_182001B02
        endif

		INSN_182001B02:

		if (constant159 != 0)
            goto INSN_182001B9D
        endif
		return

		INSN_182001B23:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182001B3E:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182001B5E:
		throw new System.NullReferenceException()

		INSN_182001B6F:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182001B9D:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void _SaveJson(System.String filePath)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<StunLocalization.DevLocalization/JsonStructure/JsonTag> list = new System.Collections.Generic.List`1<StunLocalization.DevLocalization/JsonStructure/JsonTag>()

		list..ctor()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags = this._Tags

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    StunLocalization.DevLocalization/JsonStructure/JsonTag jsonTag = new StunLocalization.DevLocalization/JsonStructure/JsonTag()

		    jsonTag..ctor()
		    jsonTag.Name = current
		    jsonTag.Description = 0

		    list.Add(jsonTag) //(T item)
		endif
        
		local4 += 1

		.Dispose()

		if (constant44 != 0)
            goto INSN_1820010C2
        endif

		if (local4 == 0)
            goto INSN_182000C6D
        endif
		System.Int32 -1 = 4294967295

		INSN_182000C6D:
		System.Collections.Generic.List`1<StunLocalization.DevLocalization/JsonStructure/JsonFolder> list2 = new System.Collections.Generic.List`1<StunLocalization.DevLocalization/JsonStructure/JsonFolder>()

		list2..ctor()

		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> folders = .GetFolders()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_182000D60
        endif
		StunLocalization.DevLocalization/JsonStructure/JsonFolder jsonFolder = new StunLocalization.DevLocalization/JsonStructure/JsonFolder()

		jsonFolder..ctor()

		System.String path = local3.Path
		jsonFolder.Path = path
		  = local3.
		jsonFolder.Tags = path

		list2.Add(jsonFolder) //(T item)

		INSN_182000D60:
		local14 += 1

		.Dispose()

		if (constant68 != 0)
            goto INSN_1820010DD
        endif

		if (local14 == 0)
            goto INSN_182000DC3
        endif
		System.Int32 local26 = local14 - 1

		INSN_182000DC3:
		System.Collections.Generic.List`1<StunLocalization.DevLocalization/JsonStructure/JsonNode> list3 = new System.Collections.Generic.List`1<StunLocalization.DevLocalization/JsonStructure/JsonNode>()

		list3..ctor()

		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> leafsSortedByKey = .GetLeafsSortedByKey()

		System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_182000FC6
        endif

		if ( == 0)
            goto INSN_182000E8C
        endif

		System.String text = local3.Text

		System.String string = .ReplaceOldColorCodes(text) //(String input)

		local3.Text = string

		INSN_182000E8C:
		  = local3.
		  = local3.
		  = local3.
		  = local3.
		StunLocalization.DevLocalization/JsonStructure/JsonNode jsonNode = new StunLocalization.DevLocalization/JsonStructure/JsonNode()

		jsonNode..ctor()
		jsonNode.Description = local39
		jsonNode.ForceEnglish = 0
		jsonNode.Guid = local3
		jsonNode.Key = local38
		  = local3.
		jsonNode.Tags = local38
		jsonNode.Text = local3
		jsonNode.TranslationState = local3
		jsonNode.Transliterate = 0

		if ( == 0)
            goto INSN_182000F67
        endif

		System.DateTime value = .Value

		INSN_182000F67:
		System.DateTime minValue = System.DateTime.MinValue
		jsonNode.TimeModified = minValue

		list3.Add(jsonNode) //(T item)

		INSN_182000FC6:

		.Dispose()

		if (constant108 != 0)
            goto INSN_1820010FD
        endif
		StunLocalization.DevLocalization/JsonStructure jsonStructure = new StunLocalization.DevLocalization/JsonStructure()

		jsonStructure..ctor()
		jsonStructure.Version = 3
		jsonStructure.Folders = list2
		jsonStructure.Tags = list
		jsonStructure.Nodes = list3
		System.Int32 1 = 1

		System.String string2 = Newtonsoft.Json.JsonConvert.SerializeObject(jsonStructure, 1) //(Object value, Formatting formatting)

		System.IO.File.WriteAllText()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1820010C2:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1820010DD:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1820010FD:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.String ReplaceOldColorCodes(System.String input)

		System.String string = input.Replace("^-", "{-}") //(String oldValue, String newValue)

		System.String string2 = string.Replace("^1", "{1}") //(String oldValue, String newValue)

		System.String string3 = string2.Replace("^2", "{2}") //(String oldValue, String newValue)

		System.String string4 = string3.Replace("^3", "{3}") //(String oldValue, String newValue)

		System.String string5 = string4.Replace("^4", "{4}") //(String oldValue, String newValue)

		System.String string6 = string5.Replace("^5", "{5}") //(String oldValue, String newValue)
		return string6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> GetFolders()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list..ctor()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree
		ulong local3 = 0
		System.Int32 32 = 32

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = localizationTree._items
		     local6 = _items[]

		    System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationTreeNode> allFolders = local6.GetAllFolders()

		    list.AddRange(allFolders) //(IEnumerable`1 collection)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree2 = this.LocalizationTree
		    local3 += 1
		     += 8
		endwhile
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> GetLeafsSortedByGUID()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list..ctor()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree
		ulong local3 = 0
		System.Int32 32 = 32

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = localizationTree._items
		     local6 = _items[]

		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> allLeafs = local6.GetAllLeafs()

		    list.AddRange(allLeafs) //(IEnumerable`1 collection)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree2 = this.LocalizationTree
		    local3 += 1
		     += 8
		endwhile
        
		System.Comparison`1<StunLocalization.LocalizationTreeNode> <>9__18_0 = StunLocalization.DevLocalization/<>c.<>9__18_0

		if (<>9__18_0 != 0)
            goto INSN_181FFD908
        endif
		StunLocalization.DevLocalization/<>c <>c = StunLocalization.DevLocalization/<>c.<>9
		System.Comparison`1<StunLocalization.LocalizationTreeNode> comparison = new System.Comparison`1<StunLocalization.LocalizationTreeNode>()

		comparison..ctor(<>c, {'<GetLeafsSortedByGUID>b__18_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		StunLocalization.DevLocalization/<>c.<>9 = comparison

		INSN_181FFD908:

		list.Sort(comparison) //(Comparison`1 comparison)
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> GetLeafsSortedByKey()

		if (constant1 == 0)
		endif
        
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list..ctor()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree
		ulong local3 = 0
		System.Int32 32 = 32

		while (local3 < )
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = localizationTree._items
		     local6 = _items[]

		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> allLeafs = local6.GetAllLeafs()

		    list.AddRange(allLeafs) //(IEnumerable`1 collection)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree2 = this.LocalizationTree
		    local3 += 1
		     += 8
		endwhile
        
		System.Comparison`1<StunLocalization.LocalizationTreeNode> <>9__19_0 = StunLocalization.DevLocalization/<>c.<>9__19_0

		if (<>9__19_0 != 0)
            goto INSN_181FFDB38
        endif
		StunLocalization.DevLocalization/<>c <>c = StunLocalization.DevLocalization/<>c.<>9
		System.Comparison`1<StunLocalization.LocalizationTreeNode> comparison = new System.Comparison`1<StunLocalization.LocalizationTreeNode>()

		comparison..ctor(<>c, {'<GetLeafsSortedByKey>b__19_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		StunLocalization.DevLocalization/<>c.<>9 = comparison

		INSN_181FFDB38:

		list.Sort(comparison) //(Comparison`1 comparison)
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void Log(System.String log)
		System.Action`1<System.String> onLog = this._Settings.OnLog

		if (onLog != 0)

		    onLog.Invoke(log) //(T obj)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void LogError(System.String error)
		StunLocalization.LocalizationSettings _Settings = this._Settings

		if (_Settings != 0)

		    _Settings.Invoke(error) //(T obj)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void LogWarning(System.String warning)
		System.Action`1<System.String> onWarning = this._Settings.OnWarning

		if (onWarning != 0)

		    onWarning.Invoke(warning) //(T obj)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	StunLocalization.LocalizationTreeNode Get(System.String guidString)
		ulong local2 = 0

		System.Boolean boolean = System.Guid.TryParse(guidString, local2) //(String input, Guid& result)

		if (boolean != False)

		    StunLocalization.LocalizationTreeNode localizationTreeNode = this.Get()
		    return localizationTreeNode
		endif
        
		ulong local8 = 0
		return local8



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	StunLocalization.LocalizationTreeNode Get(System.Guid guid)

		StunLocalization.LocalizationTreeNode localizationTreeNode = this.Get()
		return localizationTreeNode



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	StunLocalization.LocalizationTreeNode Get(System.Guid guid, System.Boolean& exists)
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath = this.GuidToPath
		ulong local4 = 0

		System.Boolean boolean = guidToPath.ContainsKey()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath2 = this.GuidToPath

		    System.String item = guidToPath2.Item

		    StunLocalization.LocalizationTreeNode localizationTreeNode = this.Get(item, exists) //(String key, Boolean& exists)

		    if (localizationTreeNode != 0)
                goto INSN_181FFE330
            endif
		endif
        

		System.String string = .ToString()

		System.String string2 = System.String.Concat("Could not find localization key in default! Key doesnt seem to exist: ", string) //(String str0, String str1)
		StunLocalization.LocalizationSettings _Settings = this._Settings

		if (_Settings == 0)
            goto INSN_181FFE32B
        endif

		_Settings.Invoke(string2) //(T obj)

		INSN_181FFE32B:
		ulong local18 = 0

		INSN_181FFE330:
		return local18
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	StunLocalization.LocalizationTreeNode Get(System.String key, System.Boolean& exists)

		[instruction error - managed method being called is null]

		if (Char[] == 0)
		    System.Char[] local4 = new System.Char[1]
		    local4[0] = 46

		    System.String[] stringArray = key.Split(local4) //(Char[] separator)
		    ulong local7 = 0
		    ulong local8 = 0
		    ulong local9 = 0
		    System.Int32 length = stringArray.Length

		    if (local7 < length)
		        ulong local11 = 0

		        if (local8 != 0)

		            if (local9 != length)
		                  = local8.

		                if (local11 >= )
                            goto INSN_181FFE655
                        endif
		                System.String string = stringArray[local9]
		                  = length.

		                [instruction error - managed method being called is null]

		                if (length == 0)
		                    local11 += 1
		                endif
                        
		                  = local8.
		            endif
                    
		              = local8.

		            if (local11 >= )
                        goto INSN_181FFE655
                    endif
		            System.String string2 = stringArray[local9]
		              = length.

		            [instruction error - managed method being called is null]

		            if (length == 0)
                        goto INSN_181FFE5D8
                    endif
		              = local8.

		            if ( == 0)
                        goto INSN_181FFE65E
                    endif

		            INSN_181FFE5D8:
		            local11 += 1
		        endif
                
		        System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree

		        if (local11 >= )
                    goto INSN_181FFE655
                endif
		        System.String string3 = stringArray[local9]
		          = length.

		        [instruction error - managed method being called is null]

		        if (length != 0)
                    goto INSN_181FFE637
                endif
		        local11 += 1

		        INSN_181FFE637:
		        System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree2 = this.LocalizationTree

		        INSN_181FFE655:
		        local9 += 1

		        INSN_181FFE65E:
		          = length.
		    else
		        ulong local20 = 0
		    endif
            
		    return local20
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Boolean HasKey(System.String keyPath)

		StunLocalization.LocalizationTreeNode localizationTreeNode = this.Get()
		return local3



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Boolean HasGuid(System.String guidString)
		ulong local2 = 0

		System.Boolean boolean = System.Guid.TryParse(guidString, local2) //(String input, Guid& result)

		if (boolean != False)
		    System.Guid empty = System.Guid.Empty

		    System.Boolean boolean2 = System.Guid.op_Equality(local2, empty) //(Guid a, Guid b)

		    if (boolean2 == False)
		        System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath = this.GuidToPath

		        System.Boolean boolean3 = guidToPath.ContainsKey(local2) //(TKey key)

		        if (boolean3 != False)

		            StunLocalization.LocalizationTreeNode localizationTreeNode = this.Get()
		            return local11
		        endif
                
		        ulong local13 = 0
		        return local13
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Boolean HasGuid(System.Guid guid)
		System.Guid empty = System.Guid.Empty

		System.Boolean boolean = System.Guid.op_Equality()

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath = this.GuidToPath

		    System.Boolean boolean2 = guidToPath.ContainsKey()

		    if (boolean2 != False)

		        StunLocalization.LocalizationTreeNode localizationTreeNode = this.Get()
		        return local10
		    endif
            
		    ulong local13 = 0
		    return local13
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.String ChangeKey(StunLocalization.LocalizationTreeNode node, System.String key)
		System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex()

		regex..ctor("[^a-zA-Z0-9_]") //(String pattern)

		System.String string = regex.Replace(key, "") //(String input, String replacement)
		node.Name = string

		System.String path = node.Path
		node.LocalizationData = path

		node.RefreshLocalizationKey()
		System.Guid guid = node.LocalizationData.Guid
		System.Guid empty = System.Guid.Empty

		System.Boolean boolean = System.Guid.op_Inequality(guid, empty) //(Guid a, Guid b)

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath = this.GuidToPath
		    System.Guid guid2 = node.LocalizationData.Guid

		    System.Boolean boolean2 = guidToPath.ContainsKey(guid2) //(TKey key)

		    if (boolean2 != False)
		        System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath2 = this.GuidToPath
		        System.Guid guid3 = node.LocalizationData.Guid

		        System.Boolean boolean3 = guidToPath2.Remove(guid3) //(TKey key)
		    endif
            
		    System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath3 = this.GuidToPath
		    System.Guid guid4 = node.LocalizationData.Guid

		    System.String path2 = node.Path

		    guidToPath3.set_Item(guid4, path2) //(TKey key, TValue value)
		endif
        
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	StunLocalization.LocalizationTreeNode AddKey(System.String key, System.Nullable`1<System.DateTime> timeModified, System.Guid guid, System.String text, System.String description, System.Boolean forceEnglish, System.Boolean transliterate, System.String[] tags, StunLocalization.TranslationState state)
		ulong local10 = 0
		ulong local11 = 0
		System.Guid empty = System.Guid.Empty

		System.Boolean boolean = System.Guid.op_Equality()

		if (boolean == False)
		    ulong local17 = 0

		    System.Boolean boolean2 = System.Guid.op_Equality()

		    if (boolean2 == False)
                goto INSN_181FFBD58
            endif
		endif
        

		System.Guid guid = System.Guid.NewGuid()
		guid._a = constant31

		INSN_181FFBD58:
		ulong local23 = 0
		ulong local25 = 0

		StunLocalization.LocalizationTreeNode localizationTreeNode = this.AddNode()

		if (localizationTreeNode == 0)
            goto INSN_181FFBE36
        endif

		localizationTreeNode.SetLocalizationData()

		INSN_181FFBE36:
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath = this.GuidToPath

		System.Boolean boolean3 = guidToPath.ContainsKey()

		if (boolean3 != False)
            goto INSN_181FFBE81
        endif
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath2 = this.GuidToPath

		guidToPath2.Add()

		INSN_181FFBE81:
		return localizationTreeNode
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	StunLocalization.LocalizationTreeNode AddNode(System.String path, System.String[] tags, System.Guid guid)
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath = this.GuidToPath
		ulong local5 = 0

		System.Boolean boolean = guidToPath.ContainsKey()

		if (boolean == False)
		    System.Char[] local8 = new System.Char[1]
		    local8[0] = 46

		    System.String[] stringArray = path.Split(local8) //(Char[] separator)
		    ulong local11 = 0

		    while (local11 < stringArray.Length)

		        if (local11 == 0)
                    goto INSN_181FFC1C9
                endif
		          = local11.

		        if (local11 < )
		            System.String string = stringArray[local11]
		              = local11.

		            [instruction error - managed method being called is null]

		            if (local11 == 0)
		                  = local11.

		                System.String gUID = local11.GUID

		                System.String string2 = .ToString()

		                [instruction error - managed method being called is null]

		                if (string2 == 0)
		                    local11 += 1
		                endif
                        
		                  = local11.
		                System.String string3 = stringArray[local11]
		                  = local11.

		                System.Boolean boolean2 = System.String.op_Inequality(path, string3) //(String a, String b)

		                if (boolean2 == False)
                            goto INSN_181FFC293
                        endif
		                System.String string4 = stringArray[local11]
		                System.Int32 16 = 16
		                local11. = string4
		                local11 += 1
		            endwhile
                    
		            goto INSN_181FFC29C
                    
		            System.String string5 = stringArray[local11]
		            StunLocalization.LocalizationTreeNode localizationTreeNode = new StunLocalization.LocalizationTreeNode()

		            localizationTreeNode..ctor(string5) //(String name)

		            local11.AddChild(localizationTreeNode) //(LocalizationTreeNode child)
		            local11 += 1

		            INSN_181FFC1C9:
		            System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree

		            if (local11 >= )
                        goto INSN_181FFC24B
                    endif
		              = local11.
		            System.String string6 = stringArray[local11]

		            [instruction error - managed method being called is null]

		            if (local11 != 0)
                        goto INSN_181FFC228
                    endif
		            local11 += 1

		            INSN_181FFC228:
		            System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree2 = this.LocalizationTree

		            if (local11 != 0)
                        goto INSN_181FFC293
                    endif

		            INSN_181FFC24B:
		            System.String string7 = stringArray[local11]
		            StunLocalization.LocalizationTreeNode localizationTreeNode2 = new StunLocalization.LocalizationTreeNode()

		            localizationTreeNode2..ctor(string7) //(String name)
		            System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree3 = this.LocalizationTree

		            localizationTree3.Add(localizationTreeNode2) //(T item)

		            INSN_181FFC293:
		            local11 += 1

		            INSN_181FFC29C:

		            if (constant56 == 0)
                        goto INSN_181FFC3C1
                    endif
		            StunLocalization.DevLocalization/<>c__DisplayClass32_0 enumeratorInstance = new StunLocalization.DevLocalization/<>c__DisplayClass32_0()
		            ulong local36 = 0

		            enumeratorInstance..ctor()
		            enumeratorInstance.tag = local36
		            System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags = this._Tags
		            System.Func`2<StunLocalization.LocalizationTag,System.Boolean> func = new System.Func`2<StunLocalization.LocalizationTag,System.Boolean>()

		            func..ctor(enumeratorInstance, {'<AddNode>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		            System.Boolean boolean3 = System.Linq.Enumerable.Any<StunLocalization.LocalizationTag>(_Tags, func) //(IEnumerable`1 source, Func`2 predicate)

		            if (boolean3 != False)
                        goto INSN_181FFC39D
                    endif
		            System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags2 = this._Tags
		            ulong local41 = 0
		            System.String string8 = enumeratorInstance.tag

		            _Tags2.Add()

		            INSN_181FFC39D:

		            if (localizationTreeNode2 == 0)
                        goto INSN_181FFC3B1
                    endif
		            System.String string9 = enumeratorInstance.tag

		            localizationTreeNode2.AddTag(string9) //(String tag)

		            INSN_181FFC3B1:
		            local11 += 1

		            INSN_181FFC3C1:
		            return localizationTreeNode2
		        endif
                

		        StunLocalization.LocalizationTreeNode localizationTreeNode3 = this.Get()
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void RemoveKey(StunLocalization.LocalizationTreeNode node)
		StunLocalization.LocalizationTreeNode Parent = node.<Parent>k__BackingField

		if (Parent != 0)
		    System.String name = node.Name

		    Parent.RemoveChild(name) //(String childName)
		    return
		endif
        
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree

		System.Boolean boolean = localizationTree.Remove(node) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void RemoveKey(System.Guid guid)
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree
		System.Int32 _size = localizationTree._size
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree2 = this.LocalizationTree
		ulong local5 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = localizationTree2._items
		 local7 = _items[]

		System.String gUID = local7.GUID

		System.String string = guid.ToString()

		System.Boolean boolean = System.String.Equals(gUID, string) //(String a, String b)

		if (boolean == False)

		    this.RemoveRecursive()
		else
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree3 = this.LocalizationTree

		    localizationTree3.RemoveAt(_size) //(Int32 index)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void RemoveRecursive(System.Guid guid, StunLocalization.LocalizationTreeNode node)
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = node._ChildNodes
		System.Int32 _size = _ChildNodes._size
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes2 = node._ChildNodes
		ulong local6 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _ChildNodes2._items
		 local8 = _items[]

		System.String gUID = local8.GUID

		System.String string = guid.ToString()

		[instruction error - managed method being called is null]

		if (string == 0)

		    this.RemoveRecursive()
		else
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes3 = node._ChildNodes

		    _ChildNodes3.RemoveAt(_size) //(Int32 index)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void SortTree()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree

		this.SortNodes(localizationTree) //(List`1 nodes)
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void SortNodes(System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> nodes)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Comparison`1<StunLocalization.LocalizationTreeNode> <>9__37_0 = StunLocalization.DevLocalization/<>c.<>9__37_0

		if (<>9__37_0 == 0)
		    StunLocalization.DevLocalization/<>c <>c = StunLocalization.DevLocalization/<>c.<>9
		    System.Comparison`1<StunLocalization.LocalizationTreeNode> comparison = new System.Comparison`1<StunLocalization.LocalizationTreeNode>()

		    comparison..ctor(<>c, {'<SortNodes>b__37_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 24
		    StunLocalization.DevLocalization/<>c.<>9 = comparison
		endif
        

		nodes.Sort(<>9__37_0) //(Comparison`1 comparison)

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_181FFFA63
        endif
		  = local2.

		this.SortNodes(local2) //(List`1 nodes)

		INSN_181FFFA63:

		.Dispose()

		if (local11 != 0)
            goto INSN_181FFFAAD
        endif
		return
		throw new System.NullReferenceException()

		INSN_181FFFAAD:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.String GetIncrementedName(System.String name, System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> nodes)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		if (1 < 1000)
		    ulong local6 = 0

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = local3.

		        [instruction error - managed method being called is null]

		        if (boolean != False)

		            System.String string = .ToString()

		            System.String string2 = System.String.Concat(name, string) //(String str0, String str1)
		            local4 += 1
		        else
		            local4 += 1
		        endif
                

		        .Dispose()

		        if (constant22 != 0)
                    goto INSN_181FFD701
                endif

		        if (local4 == 0)
                    goto INSN_181FFD6D0
                endif
		        System.Int32 -1 = 4294967295

		        INSN_181FFD6D0:

		        if (local6 == 0)
                    goto INSN_181FFD6E0
                endif
		        local5 += 1
		    endif
            
		    return name
		    throw new System.NullReferenceException()

		    INSN_181FFD701:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void CopyNode(StunLocalization.LocalizationTreeNode dragNode, StunLocalization.LocalizationTreeNode targetNode)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		if (dragNode.<IsFolder>k__BackingField == local3)
		    System.Byte byte = dragNode.LocalizationData.Guid._d
		    System.String description = dragNode.LocalizationData.Description

		    System.String path = targetNode.Path
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes = targetNode._ChildNodes
		    System.String name = dragNode.Name

		    System.String incrementedName = this.GetIncrementedName(name, _ChildNodes) //(String name, List`1 nodes)

		    System.String string = System.String.Concat(path, ".", incrementedName) //(String str0, String str1, String str2)
		    ulong local15 = 0

		    System.DateTime utcNow = System.DateTime.UtcNow
		    ulong local17 = 0

		    ..ctor(utcNow) //(T value)
		    ulong local18 = 0
		    System.Collections.Generic.List`1<System.String> _Tags = dragNode._Tags

		    System.String[] stringArray = _Tags.ToArray()

		    StunLocalization.LocalizationTreeNode localizationTreeNode = this.AddKey()
		    System.Int64 local27 = 1

		    localizationTreeNode.SetIsModified(local27) //(Boolean modified)
		    return
		endif
        

		if (targetNode == 0)
            goto INSN_181FFD1FF
        endif

		System.String path2 = targetNode.Path
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> _ChildNodes2 = targetNode._ChildNodes
		System.String name2 = dragNode.Name

		System.String incrementedName2 = this.GetIncrementedName(name2, _ChildNodes2) //(String name, List`1 nodes)

		System.String string2 = System.String.Concat(path2, ".", incrementedName2) //(String str0, String str1, String str2)

		INSN_181FFD1FF:
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree
		System.String name3 = dragNode.Name

		System.String incrementedName3 = this.GetIncrementedName(name3, localizationTree) //(String name, List`1 nodes)
		ulong local40 = 0

		StunLocalization.LocalizationTreeNode localizationTreeNode2 = this.AddNode()
		System.Collections.Generic.List`1<System.String> _Tags2 = dragNode._Tags

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_181FFD2C6
        endif

		localizationTreeNode2.AddTag(local3) //(String tag)

		INSN_181FFD2C6:
		ulong local49 = 0

		.Dispose()

		if (local48 != 0)
            goto INSN_181FFD390
        endif
		System.Int64 local50 = 32
		  = path2.

		if (local49 >= local4)
            goto INSN_181FFD360
        endif
		ulong local51 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()

		.CopyNode()
		local49 += 1
		local50 += 8

		INSN_181FFD360:
		throw new System.NullReferenceException()

		INSN_181FFD390:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void MoveNode(StunLocalization.LocalizationTreeNode dragNode, StunLocalization.LocalizationTreeNode targetNode)
		StunLocalization.LocalizationTreeNode Parent = dragNode.<Parent>k__BackingField

		if (Parent == 0)
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree

		    System.Boolean boolean = localizationTree.Remove(dragNode) //(T item)
		else
		    System.String name = dragNode.Name

		    Parent.RemoveChild(name) //(String childName)
		endif
        

		if (targetNode == 0)
            goto INSN_181FFF0B9
        endif

		targetNode.AddChild(dragNode) //(LocalizationTreeNode child)

		INSN_181FFF0B9:
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree2 = this.LocalizationTree

		localizationTree2.Add(dragNode) //(T item)

		dragNode.RefreshLocalizationKey()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.String[] GetSourceFiles()
		System.String[] local1 = new System.String[4]

		if ("*.prefab" != 0)

		    if ("*.prefab" == 0)
                goto INSN_181FFE163
            endif
		endif
        
		local1[0] = "*.prefab"

		if ("*.sjson" == 0)
            goto INSN_181FFDEDE
        endif

		if ("*.sjson" == 0)
            goto INSN_181FFE183
        endif

		INSN_181FFDEDE:
		local1[1] = "*.sjson"

		if ("*.asset" == 0)
            goto INSN_181FFDF23
        endif

		if ("*.asset" == 0)
            goto INSN_181FFE1A3
        endif

		INSN_181FFDF23:
		local1[2] = "*.asset"

		if ("*.json" == 0)
            goto INSN_181FFDF68
        endif

		if ("*.json" == 0)
            goto INSN_181FFE1C3
        endif

		INSN_181FFDF68:
		local1[3] = "*.json"
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		System.String localizationPath = this._Settings.LocalizationPath

		System.String string = System.IO.Path.Combine(localizationPath, "..\\..\\Assets") //(String path1, String path2)

		list2.Add(string) //(T item)
		System.String localizationPath2 = this._Settings.LocalizationPath

		System.String string2 = System.IO.Path.Combine(localizationPath2, "..\\..\\Battlerite") //(String path1, String path2)

		list2.Add(string2) //(T item)
		System.String localizationPath3 = this._Settings.LocalizationPath

		System.String string3 = System.IO.Path.Combine(localizationPath3, "..\\..\\..\\ProjectHContent\Assets\GUI") //(String path1, String path2)

		list2.Add(string3) //(T item)
		ulong local13 = 0
		ulong local14 = 0

		while (local14 < )
		    ulong local15 = 0

		    while (local15 < local1.Length)
		        System.String string4 = local1[local15]
		        System.Int32 1 = 1

		        System.String[] files = System.IO.Directory.GetFiles(local14, string4, 1) //(String path, String searchPattern, SearchOption searchOption)
		        ulong local19 = 0

		        if (local19 < files.Length)
		            System.String string5 = files[local19]

		            System.String fullPath = System.IO.Path.GetFullPath(string5) //(String path)

		            list.Add(fullPath) //(T item)
		            local19 += 1
		        endwhile
                
		        goto INSN_181FFE15D
                
		        local15 += 1
		    endwhile
            
		    local13 += 1
		    local14 = local13
		endwhile
        

		System.String[] stringArray = list.ToArray()
		return stringArray

		INSN_181FFE15D:
		throw new System.NullReferenceException()

		INSN_181FFE163:

		INSN_181FFE183:

		INSN_181FFE1A3:

		INSN_181FFE1C3:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.String GetPath(System.String guidString)
		ulong local2 = 0

		System.Boolean boolean = System.Guid.TryParse(guidString, local2) //(String input, Guid& result)

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath = this.GuidToPath

		    System.Boolean boolean2 = guidToPath.ContainsKey(local2) //(TKey key)

		    if (boolean2 == False)
		        return "Invalid Key"
		    endif
            
		    System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath2 = this.GuidToPath

		    System.String item = guidToPath2.Item
		    return item
		endif
        
		return guidString
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.String GetPath(System.Guid guid)
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath = this.GuidToPath

		System.Boolean boolean = guidToPath.ContainsKey()

		if (boolean == False)
		    return "Invalid Key"
		endif
        
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> guidToPath2 = this.GuidToPath

		System.String item = guidToPath2.Item
		return item
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	StunLocalization.LocalizationTag AddTag(System.String tag, System.String description)
		ulong local3 = 0
		StunLocalization.DevLocalization/<>c__DisplayClass44_0 enumeratorInstance = new StunLocalization.DevLocalization/<>c__DisplayClass44_0()

		enumeratorInstance..ctor()
		enumeratorInstance.tag = description
		System.Text.RegularExpressions.Regex regex = new System.Text.RegularExpressions.Regex()

		regex..ctor("[^a-zA-Z0-9]") //(String pattern)
		System.String string = enumeratorInstance.tag

		System.String string2 = regex.Replace(string, "") //(String input, String replacement)
		enumeratorInstance.tag = string2
		  = tag.
		System.Func`2<StunLocalization.LocalizationTag,System.Boolean> func = new System.Func`2<StunLocalization.LocalizationTag,System.Boolean>()

		func..ctor(enumeratorInstance, {'<AddTag>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Boolean boolean = System.Linq.Enumerable.Any<StunLocalization.LocalizationTag>()

		if (boolean != False)
		      = tag.
		    System.Func`2<StunLocalization.LocalizationTag,System.Boolean> func2 = new System.Func`2<StunLocalization.LocalizationTag,System.Boolean>()

		    func2..ctor(enumeratorInstance, {'<AddTag>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    StunLocalization.LocalizationTag localizationTag = System.Linq.Enumerable.First<StunLocalization.LocalizationTag>()
		    this. = constant32
		    return this
		endif
        
		System.String string3 = enumeratorInstance.tag
		  = tag.

		.Add()
		this. = string3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Collections.Generic.List`1<StunLocalization.LocalizationTag> GetTags()
		System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags = this._Tags
		return _Tags



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void ModifyTag(System.String name, System.String newName, System.String newDescription)
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags = this._Tags
		System.Int32 32 = 32

		if (local6 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Tags._items
		     local10 = _items[]
		     local12 = _items[]

		    [instruction error - managed method being called is null]

		    if (_items == 0)
		        local6 += 1
		         += 16
		        System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags2 = this._Tags
		    endwhile
            
		    goto INSN_181FFEF31
            
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags3 = this._Tags

		    _Tags3.set_Item()
		else

		    StunLocalization.LocalizationTag localizationTag = .AddTag()
		endif
        
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_181FFEFB4
        endif

		local5.ModifyTag(name, newName) //(String name, String newName)

		INSN_181FFEFB4:

		.Dispose()

		if (local22 != 0)
            goto INSN_181FFF017
        endif
		return
		throw new System.NullReferenceException()

		INSN_181FFF017:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void RemoveTag(System.String name)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags = this._Tags
		System.Int32 32 = 32

		while (local3 < )
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _Tags._items
		     local7 = _items[]
		     local9 = _items[]

		    [instruction error - managed method being called is null]

		    if (_items == 0)
		        local3 += 1
		         += 16
		        System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags2 = this._Tags
		    endwhile
            
		    goto INSN_181FFF533
            
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTag> _Tags3 = this._Tags

		    System.Boolean boolean = _Tags3.Remove()

		    INSN_181FFF533:
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = this.LocalizationTree

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_181FFF590
            endif

		    local2.RemoveTag(name) //(String tag)

		    INSN_181FFF590:

		    .Dispose()

		    if (local18 != 0)
                goto INSN_181FFF5F9
            endif
		    return
		    throw new System.NullReferenceException()

		    INSN_181FFF5F9:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void CalculateAllReferences()
		. = 18446744073709551614
		ulong local1 = 0
		System.Diagnostics.Stopwatch stopwatch = new System.Diagnostics.Stopwatch()

		stopwatch..ctor()

		stopwatch.Start()

		System.String[] sourceFiles = this.GetSourceFiles()

		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> leafsSortedByGUID = this.GetLeafsSortedByGUID()
		System.Int32 32 = 32
		System.Int32 _size = leafsSortedByGUID._size

		if (local1 < _size)
		    ulong local10 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = leafsSortedByGUID._items
		     local12 = _items[]
		    local12. = local1
		    local1 += 1
		     += 8
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Int32>()

		dictionary..ctor()

		if (local1 >= sourceFiles.Length)
            goto INSN_181FFCB7C
        endif
		System.String string = sourceFiles[local1]

		System.Boolean boolean = string.Contains("Localization") //(String value)

		if (boolean != False)
            goto INSN_181FFCB74
        endif
		System.IO.StreamReader streamReader = new System.IO.StreamReader()

		streamReader..ctor(string) //(String path)

		System.String string2 = streamReader.ReadToEnd()

		System.Text.RegularExpressions.MatchCollection matchCollection = System.Text.RegularExpressions.Regex.Matches(string2, "[0-9a-f]{32}") //(String input, String pattern)

		System.Collections.IEnumerator enumerator = matchCollection.GetEnumerator()

		if (enumerator == 0)
            goto INSN_181FFCAB6
        endif

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		[instruction error - managed method being called is null]

		System.Int32 item = dictionary.Item
		System.Int32 local30 = item + 1
		throw new System.NullReferenceException()
		endwhile
    
		goto INSN_181FFCD01
    

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		INSN_181FFCAB6:
		local1 += 1
		ulong local35 = 0

		if (sourceFiles == 0)
        goto INSN_181FFCB43
    endif

		INSN_181FFCB43:

		if (local1 != 0)
        goto INSN_181FFCD07
    endif

		if (local1 == 0)
        goto INSN_181FFCB74
    endif
		System.Int32 -1 = 4294967295

		INSN_181FFCB74:
		local1 += 1

		INSN_181FFCB7C:
		System.Int64 local38 = 32
		System.Int32 _size2 = leafsSortedByGUID._size

		if (local35 >= _size2)
        goto INSN_181FFCC46
    endif
		ulong local40 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = leafsSortedByGUID._items
		 local42 = _items2[local38]

		System.String gUID = local42.GUID
		throw new System.NullReferenceException()

		if (local45 == 0)
        goto INSN_181FFCC37
    endif

		System.String gUID2 = local45.GUID

		System.Int32 item2 = dictionary.Item
		local45._message = item2

		INSN_181FFCC37:
		local35 += 1
		local38 += 8

		INSN_181FFCC46:

		stopwatch.Stop()

		System.Int64 elapsedMilliseconds = stopwatch.ElapsedMilliseconds

		System.String string3 = .ToString()

		System.String string4 = System.String.Concat("Finding Localization References: ", string3, "ms.") //(String str0, String str1, String str2)

		System.Console.Write(string4) //(String value)
		return
		throw new System.NullReferenceException()

		INSN_181FFCD07:



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void Dispose(System.Boolean disposing)

		if (this.disposedValue == False)
		    this.disposedValue = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.DevLocalization
	System.Void Dispose()

		base.Dispose()
		return


