Type: LocalizationIO


	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Boolean Export(StunLocalization.DevLocalization localization, StunLocalization.ExportSettings settings, System.Int32& exportCount)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		exportCount.m_value = local4
		  = .
		StunLocalization.ExportMethod exportMethod = settings.ExportMethod
		System.String[] includeTags = settings.IncludeTags

		System.String string = System.IO.Path.Combine()

		System.String directoryName = System.IO.Path.GetDirectoryName(string) //(String path)

		System.Boolean boolean = System.IO.Directory.Exists(directoryName) //(String path)

		if (boolean == False)

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(directoryName) //(String path)
		endif
        
		System.String[] includeTags2 = settings.IncludeTags

		if (boolean == False)
            goto INSN_18258468F
        endif
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> localizationTree = localization.LocalizationTree

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_182584623
        endif

		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> allLeafs = local3.GetAllLeafs()
		System.Comparison`1<StunLocalization.LocalizationTreeNode> <>9__1_0 = StunLocalization.LocalizationIO/<>c.<>9__1_0

		if (<>9__1_0 != 0)
            goto INSN_182584546
        endif
		StunLocalization.LocalizationIO/<>c <>c = StunLocalization.LocalizationIO/<>c.<>9
		System.Comparison`1<StunLocalization.LocalizationTreeNode> comparison = new System.Comparison`1<StunLocalization.LocalizationTreeNode>()

		comparison..ctor(<>c, {'<Export>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		StunLocalization.LocalizationIO/<>c.<>9 = comparison

		INSN_182584546:

		allLeafs.Sort(comparison) //(Comparison`1 comparison)

		if ( <= 0)
            goto INSN_182584471
        endif

		System.String directoryName2 = System.IO.Path.GetDirectoryName(string) //(String path)
		  = local3.

		System.String string2 = System.String.Concat(string, ".csv") //(String str0, String str1)

		System.String string3 = System.IO.Path.Combine(directoryName2, string2) //(String path1, String path2)
		StunLocalization.ExportMethod exportMethod2 = settings.ExportMethod
		System.String[] includeTags3 = settings.IncludeTags

		StunLocalization.LocalizationIO.ExportFile()

		INSN_182584623:
		local4 += 1
		ulong local38 = 0

		.Dispose()

		if (string != 0)
            goto INSN_182584766
        endif

		if (local4 == 0)
            goto INSN_18258468F
        endif
		System.Int32 -1 = 4294967295

		if ( == 226)
            goto INSN_18258470B
        endif

		INSN_18258468F:

		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> leafsSortedByKey = .GetLeafsSortedByKey()

		StunLocalization.LocalizationIO.ExportFile()

		INSN_18258470B:

		if (leafsSortedByKey == 0)
            goto INSN_18258473F
        endif
		System.Int64 local42 = 0x7D0

		System.Threading.Thread.Sleep(local42) //(Int32 millisecondsTimeout)
		ulong local44 = 0

		.Save(local44) //(Boolean callbacks)

		INSN_18258473F:
		System.Int64 local45 = 1
		return local45
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182584766:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Void ExportFile(StunLocalization.ExportSettings settings, System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> nodes, System.String filename, System.Int32& exportCount)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		System.String[] includeTags = settings.IncludeTags

		if (constant21 != 0)
		    System.Func`2<StunLocalization.LocalizationTreeNode,System.Boolean> <>9__2_0 = StunLocalization.LocalizationIO/<>c.<>9__2_0

		    if (<>9__2_0 == 0)
		        StunLocalization.LocalizationIO/<>c <>c = StunLocalization.LocalizationIO/<>c.<>9
		        System.Func`2<StunLocalization.LocalizationTreeNode,System.Boolean> func = new System.Func`2<StunLocalization.LocalizationTreeNode,System.Boolean>()

		        func..ctor(<>c, {'<ExportFile>b__2_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 16
		        StunLocalization.LocalizationIO/<>c.<>9 = func
		    endif
            

		    System.Collections.Generic.IEnumerable`1<StunLocalization.LocalizationTreeNode> iEnumerable = System.Linq.Enumerable.Where<StunLocalization.LocalizationTreeNode>(nodes, <>9__2_0) //(IEnumerable`1 source, Func`2 predicate)

		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list = System.Linq.Enumerable.ToList<StunLocalization.LocalizationTreeNode>(iEnumerable) //(IEnumerable`1 source)
		endif
        
		  = .

		System.String string = System.IO.Path.Combine()
		StunLocalization.ExportMethod exportMethod = settings.ExportMethod
		System.String[] includeTags2 = settings.IncludeTags

		if (Path == 0)
            goto INSN_182583B31
        endif
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list2 = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list2..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_182583AB3
        endif

		if ( == 2)
            goto INSN_182583A70
        endif

		list2.Add(local4) //(T item)

		INSN_182583AB3:
		local6 += 1

		.Dispose()

		if (local5 != 0)
            goto INSN_1825841C7
        endif

		if (local6 == 0)
            goto INSN_182583B26
        endif
		System.Int32 -1 = 4294967295

		INSN_182583B26:

		INSN_182583B31:
		System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list3 = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		list3..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_182583C8F
        endif
		ulong local34 = 0

		if (local34 < local33.Length)

		    [instruction error - managed method being called is null]

		    if ("" == 0)
		        System.Int64 local37 = 1

		        System.Boolean isOfTag = local4.IsOfTag(local34, local37) //(String tag, Boolean includeParents)

		        if (isOfTag != False)
		        endif
                
		        local34 += 1
		    endwhile
            
		    goto INSN_1825841ED
            

		    list3.Add(local4) //(T item)

		    INSN_182583C8F:
		    local26 += 1

		    .Dispose()

		    if (local5 != 0)
                goto INSN_1825841F8
            endif

		    if (local26 == 0)
                goto INSN_182583D0A
            endif
		    System.Int32 local40 = local26 - 1

		    INSN_182583D0A:

		    if (local40 == 0)
                goto INSN_182583EFC
            endif
		    System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> list4 = new System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>()

		    list4..ctor(list3) //(IEnumerable`1 collection)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_182583E7B
            endif
		    ulong local48 = 0

		    [instruction error - managed method being called is null]

		    if ("" == 0)
		        System.Int64 local51 = 1

		        System.Boolean isOfTag2 = local4.IsOfTag(local48, local51) //(String tag, Boolean includeParents)

		        if (isOfTag2 != False)

		            System.Boolean boolean4 = list4.Remove(local4) //(T item)
		        endif
                
		        local48 += 1
		    endwhile
            
		    goto INSN_18258421E
            
		    local40 += 1

		    .Dispose()

		    if (local5 != 0)
                goto INSN_182584229
            endif

		    if (local40 == 0)
                goto INSN_182583EF1
            endif
		    System.Int32 local55 = local40 - 1
		    local40 = local55
		    if ( == 319) local40 = local55

		    INSN_182583EF1:

		    INSN_182583EFC:

		    if ( == 0)
                goto INSN_1825841A2
            endif

		    if (local55 == 0)
                goto INSN_182584072
            endif

		    if (local55 == 0)
                goto INSN_182583FE6
            endif

		    if (local55 == 0)
                goto INSN_182583F81
            endif

		    if (local55 != 1)
                goto INSN_1825840C6
            endif

		    StunLocalization.LocalizationIO._ExportJSON(string, list4) //(String fileName, List`1 nodes)

		    INSN_182583F81:

		    StunLocalization.LocalizationIO._ExportXML(string, local48, list4) //(String filePath, Boolean includeKeyInDescription, List`1 nodes)

		    INSN_182583FE6:

		    StunLocalization.LocalizationIO._ExportCSV(string, local48, local5, list4) //(String fileName, Boolean includeKeyInDescription, ExportIdentifierType exportIdentifier, List`1 nodes)

		    INSN_182584072:

		    StunLocalization.LocalizationIO._ExportKV(string, local48, list4) //(String fileName, ExportIdentifierType exportIdentifier, List`1 nodes)

		    INSN_1825840C6:

		    if (local40 == 0)
                goto INSN_18258418C
            endif

		    System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_18258414D
            endif
		    local4. = 2

		    INSN_18258414D:

		    .Dispose()

		    if (local5 != 0)
                goto INSN_182584240
            endif

		    INSN_18258418C:

		    INSN_1825841A2:
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1825841C7:
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1825841ED:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1825841F8:
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18258421E:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182584229:

		    INSN_182584240:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Void _ExportXML(System.String filePath, System.Boolean includeKeyInDescription, System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> nodes)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Xml.XmlWriterSettings xmlWriterSettings = new System.Xml.XmlWriterSettings()

		xmlWriterSettings..ctor()

		xmlWriterSettings.Indent = True
		ulong local9 = 0

		xmlWriterSettings.NewLineOnAttributes = local9
		System.IO.FileStream fileStream = new System.IO.FileStream()
		System.Int32 2 = 2

		fileStream..ctor(filePath, 2) //(String path, FileMode mode)

		System.Xml.XmlWriter xmlWriter = System.Xml.XmlWriter.Create(fileStream, xmlWriterSettings) //(Stream output, XmlWriterSettings settings)

		xmlWriter.WriteStartDocument()

		xmlWriter.WriteStartElement("Localization") //(String localName)

		System.String string = .ToString()

		xmlWriter.WriteAttributeString("Version", string) //(String localName, String value)

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.
		      = local4.
		      = local4.
		      = local4.

		    xmlWriter.WriteStartElement("Element") //(String localName)

		    System.String string2 = .ToString()

		    xmlWriter.WriteAttributeString("Guid", string2) //(String localName, String value)

		    xmlWriter.WriteAttributeString()

		    xmlWriter.WriteAttributeString("Content", local4) //(String localName, String value)

		    if (includeKeyInDescription != False)

		        System.String string3 = System.String.Concat()
		    endif
            

		    System.String string4 = System.String.Concat()

		    xmlWriter.WriteAttributeString("Description", string4) //(String localName, String value)

		    System.String string5 = .ToString()

		    xmlWriter.WriteAttributeString("TState", string5) //(String localName, String value)

		    System.String string6 = .ToString()

		    xmlWriter.WriteAttributeString("ForceEnglish", string6) //(String localName, String value)

		    System.String string7 = .ToString()

		    xmlWriter.WriteAttributeString("Transliterate", string7) //(String localName, String value)
		      = local4.

		    System.String[] stringArray = xmlWriter.ToArray()

		    System.String string8 = System.String.Join(",", stringArray) //(String separator, String[] value)

		    xmlWriter.WriteAttributeString("Tags", string8) //(String localName, String value)

		    if ( == 0)
                goto INSN_1825869D4
            endif

		    System.DateTime value = .Value

		    System.String string9 = .ToString("yyyy-MM-dd HH:mm:ss,fff") //(String format)

		    xmlWriter.WriteAttributeString("TimeModified", string9) //(String localName, String value)

		    INSN_1825869D4:

		    xmlWriter.WriteEndElement()
		endif
        
		local3 += 1

		.Dispose()

		if (constant75 != 0)
            goto INSN_182586B21
        endif

		if (local3 == 0)
            goto INSN_182586A47
        endif
		System.Int32 -1 = 4294967295

		INSN_182586A47:

		xmlWriter.WriteEndElement()

		xmlWriter.WriteEndDocument()
		local53 += 1

		if (xmlWriter == 0)
            goto INSN_182586AB1
        endif

		INSN_182586AB1:

		if (constant87 != 0)
            goto INSN_182586B3B
        endif

		if (local53 == 0)
            goto INSN_182586AD0
        endif
		System.Int32 local56 = local53 - 1

		if ( != 464)
            goto INSN_182586AD0
        endif

		INSN_182586AD0:

		if (fileStream == 0)
            goto INSN_182586AF2
        endif

		INSN_182586AF2:

		if (constant93 != 0)
            goto INSN_182586B46
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182586B21:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182586B3B:

		INSN_182586B46:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Void _ExportKV(System.String fileName, StunLocalization.ExportIdentifierType exportIdentifier, System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> nodes)
		. = 18446744073709551614
		System.Int32 local3 = exportIdentifier.value__
		ulong local4 = 0
		ulong local5 = 0
		System.IO.FileStream fileStream = new System.IO.FileStream()
		System.Int32 2 = 2

		fileStream..ctor(fileName, 2) //(String path, FileMode mode)
		ulong local8 = 0

		System.Text.Encoding unicode = System.Text.Encoding.Unicode
		System.IO.StreamWriter streamWriter = new System.IO.StreamWriter()

		streamWriter..ctor(fileStream, unicode) //(Stream stream, Encoding encoding)

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    System.String string = .Replace("
            ", "\n") //(String oldValue, String newValue)

		    if (local3 != 0)
		          = local4.

		        System.String string2 = System.String.Concat()
		    else
		          = local4.

		        System.String string3 = .ToString()

		        System.String string4 = System.String.Concat(string3, "=", string) //(String str0, String str1, String str2)
		    endif
            

		    streamWriter.WriteLine(string4) //(String value)
		endif
        
		local5 += 1

		.Dispose()

		if (constant35 != 0)
            goto INSN_18258618C
        endif

		if (local5 == 0)
            goto INSN_1825860E9
        endif
		System.Int32 -1 = 4294967295

		if ( != 188)
            goto INSN_1825860E9
        endif

		INSN_1825860E9:

		if (streamWriter == 0)
            goto INSN_182586112
        endif

		INSN_182586112:

		if (constant42 != 0)
            goto INSN_18258619C
        endif

		if (local5 == 0)
            goto INSN_182586134
        endif
		System.Int32 -1 = 4294967295

		if ( != 188)
            goto INSN_182586134
        endif

		INSN_182586134:

		if (fileStream == 0)
            goto INSN_182586153
        endif

		INSN_182586153:

		if (constant49 != 0)
            goto INSN_1825861A7
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18258618C:
		throw new System.NullReferenceException()

		INSN_18258619C:

		INSN_1825861A7:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Void _ExportKV(System.String fileName, System.Collections.Generic.Dictionary`2<System.Guid,System.String> nodes)
		ulong local3 = 0
		ulong local4 = 0
		System.IO.FileStream fileStream = new System.IO.FileStream()
		System.Int32 2 = 2

		fileStream..ctor(fileName, 2) //(String path, FileMode mode)
		System.IO.StreamWriter streamWriter = new System.IO.StreamWriter()

		streamWriter..ctor(fileStream) //(Stream stream)

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.String string = getEnumeratorRetType.Replace("
            ", "\n") //(String oldValue, String newValue)

		    System.String string2 = .ToString()

		    System.String string3 = System.String.Concat(string2, "=", string) //(String str0, String str1, String str2)

		    streamWriter.WriteLine(string3) //(String value)
		endif
        
		local4 += 1

		.Dispose()

		if (constant33 != 0)
            goto INSN_1825864D8
        endif

		if (local4 == 0)
            goto INSN_182586447
        endif
		System.Int32 -1 = 4294967295

		if ( != 141)
            goto INSN_182586447
        endif

		INSN_182586447:

		if (streamWriter == 0)
            goto INSN_182586473
        endif

		INSN_182586473:

		if (constant40 != 0)
            goto INSN_1825864E8
        endif

		if (local4 == 0)
            goto INSN_182586491
        endif
		System.Int32 -1 = 4294967295

		if ( != 141)
            goto INSN_182586491
        endif

		INSN_182586491:

		if (fileStream == 0)
            goto INSN_1825864B3
        endif

		INSN_1825864B3:

		if (constant47 != 0)
            goto INSN_1825864F3
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1825864D8:
		throw new System.NullReferenceException()

		INSN_1825864E8:

		INSN_1825864F3:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Collections.Generic.Dictionary`2<System.Guid,System.String> ImportKV(System.IO.Stream stream)
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.Guid,System.String>()

		dictionary..ctor()
		System.IO.StreamReader streamReader = new System.IO.StreamReader()

		streamReader..ctor(stream) //(Stream stream)

		System.Boolean endOfStream = streamReader.EndOfStream

		if (endOfStream != False)
            goto INSN_182584FC8
        endif

		System.String string = streamReader.ReadLine()
		System.Int64 local10 = 61

		System.Int32 int32 = string.IndexOf(local10) //(Char value)
		System.Int32 local13 = int32 + 1

		if (int32 < string.m_stringLength)
		endwhile
        
		goto INSN_182585033
        
		ulong local15 = 0

		System.String string2 = string.Substring(local15, int32) //(Int32 startIndex, Int32 length)
		System.Int32 m_stringLength = string.m_stringLength
		m_stringLength -= local13

		System.String string3 = string.Substring(local13, m_stringLength) //(Int32 startIndex, Int32 length)
		System.Guid empty = System.Guid.Empty

		System.Boolean boolean = System.Guid.TryParse(string2, empty) //(String input, Guid& result)
		System.Guid empty2 = System.Guid.Empty

		System.Boolean boolean2 = System.Guid.op_Equality(empty, empty2) //(Guid a, Guid b)

		if (boolean2 == False)

		    System.String string4 = string3.Replace("\n", "
            ") //(String oldValue, String newValue)

		    dictionary.set_Item(empty, string4) //(TKey key, TValue value)

		    INSN_182584FC8:

		    if (streamReader == 0)
                goto INSN_182585006
            endif

		    INSN_182585006:

		    if (local28 != 0)
                goto INSN_182585039
            endif
		    return dictionary
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182585033:
		    throw new System.NullReferenceException()

		    INSN_182585039:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Collections.Generic.Dictionary`2<System.Guid,System.String> ImportCSV(System.IO.Stream stream)
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.Guid,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.Guid,System.String>()

		dictionary..ctor()
		System.IO.StreamReader streamReader = new System.IO.StreamReader()

		streamReader..ctor(stream) //(Stream stream)

		System.Boolean endOfStream = streamReader.EndOfStream

		if (endOfStream != False)
            goto INSN_182584B1E
        endif

		System.String string = streamReader.ReadLine()

		if (local2 < string.m_stringLength)
		endwhile
        
		goto INSN_182584B6C
        
		local2 += 1
		endwhile
    
		goto INSN_182584B66
    

		if (streamReader == 0)
        goto INSN_182584B50
    endif

		INSN_182584B50:

		if (local9 != 0)
        goto INSN_182584B72
    endif
		return dictionary

		INSN_182584B66:
		throw new System.NullReferenceException()

		INSN_182584B6C:
		throw new System.NullReferenceException()

		INSN_182584B72:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> ImportJson(System.String fileName, System.Collections.Generic.List`1<StunLocalization.LocalizationCode>& codes)

		System.String string = System.IO.File.ReadAllText(fileName) //(String path)

		StunLocalization.LocalizationIO/JsonStructure jsonStructure = Newtonsoft.Json.JsonConvert.DeserializeObject<StunLocalization.LocalizationIO/JsonStructure>(string) //(String value)
		System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String>()

		dictionary..ctor()
		ulong local6 = 0
		System.Int32 32 = 32
		System.Collections.Generic.List`1<StunLocalization.LocalizationIO/JsonStructure/JsonNode> nodes = jsonStructure.Nodes
		System.Int32 _size = nodes._size

		if (local6 < _size)
		    ulong local9 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = nodes._items
		     local11 = _items[]
		      = .

		    ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromGuid()
		    System.Collections.Generic.List`1<StunLocalization.LocalizationIO/JsonStructure/JsonNode> nodes2 = jsonStructure.Nodes
		    ulong local15 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items2 = nodes2._items
		     local17 = _items2[]
		      = .

		    dictionary.Add()
		    local6 += 1
		     += 8
		endif
        
		System.Collections.Generic.List`1<StunLocalization.LocalizationCode> codes = jsonStructure.Codes

		if (codes == 0)
            goto INSN_182584D4E
        endif

		.AddRange(codes) //(IEnumerable`1 collection)

		INSN_182584D4E:
		return dictionary
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Void _ExportJSON(System.String fileName, System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> nodes)
		ulong local3 = 0
		StunLocalization.LocalizationIO/JsonStructure jsonStructure = new StunLocalization.LocalizationIO/JsonStructure()

		jsonStructure..ctor()
		System.Collections.Generic.List`1<StunLocalization.LocalizationIO/JsonStructure/JsonNode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationIO/JsonStructure/JsonNode>()

		list..ctor()
		jsonStructure.Nodes = list

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == 0)
		        System.Int32 72 = 72

		        System.String string = .ToString()
		    else
		    endif
            

		    System.Boolean boolean2 = System.Guid.TryParse("", local3) //(String input, Guid& result)

		    if (boolean2 != False)
		        System.Collections.Generic.List`1<StunLocalization.LocalizationIO/JsonStructure/JsonNode> nodes = jsonStructure.Nodes
		        StunLocalization.LocalizationIO/JsonStructure/JsonNode jsonNode = new StunLocalization.LocalizationIO/JsonStructure/JsonNode()

		        jsonNode..ctor()
		        jsonNode.Guid = local3

		        System.String text = local3.Text
		        jsonNode.Text = text

		        nodes.Add(jsonNode) //(T item)
		    endif
            

		    .Dispose()

		    if (local20 != 0)
                goto INSN_182585E3B
            endif
		      = .

		    System.String string2 = System.IO.Path.Combine()
		    System.Collections.Generic.List`1<StunLocalization.LocalizationCode> list2 = new System.Collections.Generic.List`1<StunLocalization.LocalizationCode>()

		    list2..ctor()

		    System.Boolean boolean3 = System.IO.File.Exists(string2) //(String path)

		    if (boolean3 == False)
                goto INSN_182585DB4
            endif

		    System.String string3 = System.IO.File.ReadAllText(string2) //(String path)

		    System.Collections.Generic.List`1<StunLocalization.LocalizationCode> list3 = Newtonsoft.Json.JsonConvert.DeserializeObject<System.Collections.Generic.List`1<StunLocalization.LocalizationCode>>(string3) //(String value)

		    INSN_182585DB4:
		    jsonStructure.Codes = list3
		    System.Int32 1 = 1

		    System.String string4 = Newtonsoft.Json.JsonConvert.SerializeObject(jsonStructure, 1) //(Object value, Formatting formatting)

		    System.IO.File.WriteAllText()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182585E3B:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Void _ExportCSV(System.String fileName, System.Boolean includeKeyInDescription, StunLocalization.ExportIdentifierType exportIdentifier, System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode> nodes)
		. = 18446744073709551614
		System.Int32 local4 = exportIdentifier.value__
		ulong local5 = 0
		ulong local6 = 0
		System.IO.FileStream fileStream = new System.IO.FileStream()
		System.Int32 2 = 2

		fileStream..ctor(fileName, 2) //(String path, FileMode mode)
		ulong local9 = 0

		System.Text.Encoding unicode = System.Text.Encoding.Unicode
		System.IO.StreamWriter streamWriter = new System.IO.StreamWriter()

		streamWriter..ctor(fileStream, unicode) //(Stream stream, Encoding encoding)

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local5.

		    System.String string = .Replace("
            ", "\n") //(String oldValue, String newValue)

		    System.String string2 = string.Replace(""", "'") //(String oldValue, String newValue)

		    if ( != 0)

		        System.String path = local5.Path

		        System.String string3 = System.String.Concat("", path) //(String str0, String str1)
		    endif
            

		    [instruction error - managed method being called is null]

		    if (string2 != 0)
                goto INSN_1825855CE
            endif

		    System.String string4 = System.String.Concat("", "
            ") //(String str0, String str1)

		    INSN_1825855CE:
		      = local5.

		    System.String string5 = .Replace("\n", "
            ") //(String oldValue, String newValue)

		    System.String string6 = System.String.Concat(string4, string5) //(String str0, String str1)

		    if ( == 0)
                goto INSN_182585617
            endif

		    System.String string7 = System.String.Concat(string6, "
            Should only be transliterated into target language!") //(String str0, String str1)

		    INSN_182585617:

		    System.String string8 = string7.Replace(""", "'") //(String oldValue, String newValue)

		    if (local4 == 1)
                goto INSN_182585652
            endif
		    System.Int32 72 = 72

		    System.String string9 = .ToString()

		    INSN_182585652:
		      = local5.
		    System.String[] local37 = new System.String[8]
		    local37[0] = string9
		    local37[1] = ",""
		    local37[2] = string2
		    local37[3] = "","

		    System.String string10 = .ToString()
		    local37[4] = string10
		    local37[5] = ",""
		    local37[6] = string8
		    local37[7] = """

		    System.String string11 = System.String.Concat(local37) //(String[] values)

		    streamWriter.WriteLine(string11) //(String value)
		endif
        
		local6 += 1

		.Dispose()

		if (constant82 != 0)
            goto INSN_182585979
        endif

		if (local6 == 0)
            goto INSN_182585852
        endif
		System.Int32 -1 = 4294967295

		if ( != 384)
            goto INSN_182585852
        endif

		INSN_182585852:

		if (streamWriter == 0)
            goto INSN_182585878
        endif

		INSN_182585878:

		if (constant89 != 0)
            goto INSN_182585989
        endif

		if (local6 == 0)
            goto INSN_182585897
        endif
		System.Int32 -1 = 4294967295

		if ( != 384)
            goto INSN_182585897
        endif

		INSN_182585897:

		if (fileStream == 0)
            goto INSN_1825858B6
        endif

		INSN_1825858B6:

		if (constant96 != 0)
            goto INSN_182585994
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182585979:
		throw new System.NullReferenceException()

		INSN_182585989:

		INSN_182585994:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Collections.Generic.List`1<StunLocalization.ExportSettings> GetAvailableExportSettings()
		  = .

		System.String string = System.IO.Path.Combine()

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean != False)

		    System.String string2 = System.IO.File.ReadAllText(string) //(String path)

		    System.Collections.Generic.List`1<StunLocalization.ExportSettings> list = Newtonsoft.Json.JsonConvert.DeserializeObject<System.Collections.Generic.List`1<StunLocalization.ExportSettings>>(string2) //(String value)
		    return list
		endif
        
		System.Collections.Generic.List`1<StunLocalization.ExportSettings> list2 = new System.Collections.Generic.List`1<StunLocalization.ExportSettings>()

		list2..ctor()
		return list2



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Void RemoveGUIDSAtPath(System.String path, System.Collections.Generic.List`1<System.Guid> guidsToRemove)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.String[] files = System.IO.Directory.GetFiles(path, "*.ini") //(String path, String searchPattern)

		if (local3 < files.Length)
		    System.String string = files[local3]

		    System.Byte[] byteArray = System.IO.File.ReadAllBytes(string) //(String path)
		    System.IO.MemoryStream memoryStream = new System.IO.MemoryStream()

		    memoryStream..ctor(byteArray) //(Byte[] buffer)

		    System.Collections.Generic.Dictionary`2<System.Guid,System.String> dictionary = StunLocalization.LocalizationIO.ImportKV(memoryStream) //(Stream stream)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		    T current = enumerator.current

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.Boolean boolean2 = dictionary.ContainsKey()

		        if (boolean2 != False)

		            System.Boolean boolean3 = dictionary.Remove()
		        endif
                
		        local3 += 1

		        .Dispose()

		        if (constant34 != 0)
                    goto INSN_182585338
                endif

		        if (local3 == 0)
                    goto INSN_1825852D4
                endif
		        System.Int32 -1 = 4294967295

		        INSN_1825852D4:

		        StunLocalization.LocalizationIO._ExportKV(string, dictionary) //(String fileName, Dictionary`2 nodes)
		        local3 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()

		    INSN_182585338:



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Collections.Generic.List`1<StunLocalization.LocalizationCode> GetCodes()
		  = .

		System.String string = System.IO.Path.Combine()
		System.Collections.Generic.List`1<StunLocalization.LocalizationCode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationCode>()

		list..ctor()

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean != False)

		    System.String string2 = System.IO.File.ReadAllText(string) //(String path)

		    System.Collections.Generic.List`1<StunLocalization.LocalizationCode> list2 = Newtonsoft.Json.JsonConvert.DeserializeObject<System.Collections.Generic.List`1<StunLocalization.LocalizationCode>>(string2) //(String value)
		    return list2
		endif
        
		return list



	Generated Pseudocode:

	Declaring Type: StunLocalization.LocalizationIO
	static System.Void .cctor()
		. = "Localization"


