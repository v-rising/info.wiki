Type: Localization


	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.String get_CurrentLanguage()
		System.String _CurrentLanguage = StunLocalization.Localization._CurrentLanguage
		return _CurrentLanguage



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void set_CurrentLanguage(System.String value)
		System.String _CurrentLanguage = StunLocalization.Localization._CurrentLanguage

		System.Boolean boolean = System.String.op_Inequality(_CurrentLanguage, value) //(String a, String b)

		if (boolean != False)

		    System.Boolean boolean2 = System.String.Equals(value, "Koreana") //(String a, String b)

		    if (boolean2 != False)
		    else

		        System.Boolean boolean3 = System.String.Equals(value, "koreana") //(String a, String b)
		    endif
            
		    StunLocalization.Localization.<IsKorean>k__BackingField = boolean3

		    System.Boolean boolean4 = System.String.Equals(value, "SChinese") //(String a, String b)

		    if (boolean4 != False)
                goto INSN_18258B866
            endif

		    System.Boolean boolean5 = System.String.Equals(value, "Schinese") //(String a, String b)

		    if (boolean5 != False)
                goto INSN_18258B866
            endif

		    System.Boolean boolean6 = System.String.Equals(value, "schinese") //(String a, String b)

		    if (boolean6 != False)
                goto INSN_18258B866
            endif

		    System.Boolean boolean7 = System.String.Equals(value, "SChineseWG") //(String a, String b)
		    boolean3 = boolean7

		    INSN_18258B866:
		    System.Int64 local17 = 1
		    StunLocalization.Localization.<IsChinese>k__BackingField = local17

		    System.Boolean boolean8 = System.String.Equals(value, "Japanese") //(String a, String b)

		    if (boolean8 == False)
                goto INSN_18258B8B2
            endif

		    INSN_18258B8B2:

		    System.Boolean boolean9 = System.String.Equals(value, "japanese") //(String a, String b)
		    StunLocalization.Localization.<IsJapanese>k__BackingField = boolean9
		    System.Boolean IsJapanese = StunLocalization.Localization.<IsJapanese>k__BackingField
		    System.Int64 local24 = 1
		    System.Boolean local25 = local24 != 0
		    StunLocalization.Localization.<IsAsianLanguage>k__BackingField = local25
		endif
        
		 += 16
		StunLocalization.Localization._LocalizedStrings = value



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Boolean get_IsAsianLanguage()
		System.Boolean IsAsianLanguage = StunLocalization.Localization.<IsAsianLanguage>k__BackingField
		return IsAsianLanguage



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void set_IsAsianLanguage(System.Boolean value)
		StunLocalization.Localization.<IsAsianLanguage>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Boolean get_IsKorean()
		System.Boolean IsKorean = StunLocalization.Localization.<IsKorean>k__BackingField
		return IsKorean



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void set_IsKorean(System.Boolean value)
		StunLocalization.Localization.<IsKorean>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Boolean get_IsChinese()
		System.Boolean IsChinese = StunLocalization.Localization.<IsChinese>k__BackingField
		return IsChinese



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void set_IsChinese(System.Boolean value)
		StunLocalization.Localization.<IsChinese>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Boolean get_IsJapanese()
		System.Boolean IsJapanese = StunLocalization.Localization.<IsJapanese>k__BackingField
		return IsJapanese



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void set_IsJapanese(System.Boolean value)
		StunLocalization.Localization.<IsJapanese>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Boolean get_Initialized()
		System.Boolean Initialized = StunLocalization.Localization.<Initialized>k__BackingField
		return Initialized



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void set_Initialized(System.Boolean value)
		StunLocalization.Localization.<Initialized>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Int32 get_Version()
		System.Int32 Version = StunLocalization.Localization.<Version>k__BackingField
		return Version



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void set_Version(System.Int32 value)
		StunLocalization.Localization.<Version>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.String get_DefaultLanguage()
		  = .
		return constant5



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void Initialize(StunLocalization.LocalizationSettings settings)
		System.Action`1<System.String> onLog = settings.OnLog
		 += 48
		StunLocalization.Localization._LocalizedStrings = constant6
		System.String defaultLanguage = settings.DefaultLanguage
		StunLocalization.Localization._CurrentLanguage = onLog
		StunLocalization.Localization.OnLocalizationLoaded = defaultLanguage
		  = .
		ulong local4 = 0

		System.Boolean boolean = System.IO.Directory.Exists()

		if (boolean != False)
		    ulong local6 = 0

		    StunLocalization.Localization.LoadDefaultLanguage()
		    . = 1
		    return
		endif
        
		  = .

		System.String string = System.String.Concat("Localization file does not exist in: ", local4) //(String str0, String str1)

		StunLocalization.Localization.LogError(string) //(String error)
		return
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void LoadDefaultLanguage()
		System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String>()

		dictionary..ctor()
		StunLocalization.Localization._LocalizedStrings = dictionary
		  = .

		System.String filePath = StunLocalization.Localization.GetFilePath()

		System.Boolean boolean = System.IO.File.Exists(filePath) //(String path)

		if (boolean != False)

		    StunLocalization.Localization.LoadLocalization(filePath) //(String filePath)
		    return
		endif
        

		System.String string = System.String.Concat("Localization File path: ", filePath, " does not exist!") //(String str0, String str1, String str2)
		StunLocalization.LocalizationSettings _Settings = StunLocalization.Localization._Settings

		if (_Settings == 0)
            goto INSN_18258AAD1
        endif

		_Settings.Invoke(string) //(T obj)
		return

		INSN_18258AAD1:
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void ClearLocalization()
		ulong local0 = 0
		System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> _LocalizedStrings = StunLocalization.Localization._LocalizedStrings

		System.Int32 count = _LocalizedStrings.Count
		ProjectM.AssetGuid[] local3 = new ProjectM.AssetGuid[count]
		System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> _LocalizedStrings2 = StunLocalization.Localization._LocalizedStrings

		System.Collections.Generic.Dictionary`2/KeyCollection<ProjectM.AssetGuid,System.String> keys = _LocalizedStrings2.Keys

		keys.CopyTo()
		ulong local7 = 0
		System.Int32 length = local3.Length

		if (local7 < length)
		    local7 += 2
		    local7 += local7
		    System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> _LocalizedStrings3 = StunLocalization.Localization._LocalizedStrings

		    System.String string = .ToString()

		    _LocalizedStrings3.set_Item()
		    local7 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void LoadLanguage(System.String language)
		ulong local1 = 0

		StunLocalization.Localization.LoadDefaultLanguage()

		StunLocalization.Localization.SetLanguage(language) //(String language)

		StunLocalization.Localization.CurrentLanguage = language
		System.String _CurrentLanguage = StunLocalization.Localization._CurrentLanguage

		System.String string = System.String.Concat("Loaded Localization: ", _CurrentLanguage) //(String str0, String str1)
		  = .

		if (Localization != 0)

		    .Invoke(string) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void LoadLanguages(System.Collections.Generic.List`1<System.String> languages)
		ulong local1 = 0

		StunLocalization.Localization.LoadDefaultLanguage()
		ulong local2 = 0
		System.Int32 32 = 32
		System.Int32 _size = languages._size

		if (local2 < _size)
		    ulong local4 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = languages._items

		    StunLocalization.Localization.SetLanguage()
		    local2 += 1
		     += 8
		endif
        
		System.Int32 local7 = _size - 1
		ulong local8 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items2 = languages._items

		StunLocalization.Localization.set_CurrentLanguage()

		System.String[] stringArray = languages.ToArray()

		System.String string = System.String.Join(", ", stringArray) //(String separator, String[] value)

		System.String string2 = System.String.Concat("Loaded Localizations: ", string) //(String str0, String str1)
		  = .

		if (Localization == 0)
            goto INSN_18258AD18
        endif

		.Invoke(string2) //(T obj)

		INSN_18258AD18:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void SetLanguage(System.String language)

		System.String filePath = StunLocalization.Localization.GetFilePath(language) //(String language)
		 += 8
		StunLocalization.Localization._LocalizedStrings = filePath
		  = .

		System.Boolean boolean = System.IO.Directory.Exists()

		if (boolean != False)
		    System.String _CurrentFilePath = StunLocalization.Localization._CurrentFilePath

		    System.Boolean boolean2 = System.IO.File.Exists(_CurrentFilePath) //(String path)

		    if (boolean2 != False)
		        System.String _CurrentFilePath2 = StunLocalization.Localization._CurrentFilePath

		        StunLocalization.Localization.LoadLocalization(_CurrentFilePath2) //(String filePath)
		        return
		    endif
            
		    System.String _CurrentFilePath3 = StunLocalization.Localization._CurrentFilePath

		    System.String string = System.String.Concat("Localization File path: ", _CurrentFilePath3, " does not exist!") //(String str0, String str1, String str2)

		    StunLocalization.Localization.LogError(string) //(String error)
		    return
		endif
        
		  = .

		System.String fullPath = System.IO.Path.GetFullPath(language) //(String path)

		System.String string2 = System.String.Concat("Localization Directory path: ", fullPath, " does not exist!") //(String str0, String str1, String str2)
		StunLocalization.LocalizationSettings _Settings = StunLocalization.Localization._Settings

		if (_Settings == 0)
            goto INSN_18258B4F8
        endif

		_Settings.Invoke(string2) //(T obj)
		return

		INSN_18258B4F8:
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.String GetFilePath(System.String language)
		  = .

		System.String string = System.IO.Path.Combine()

		System.String string2 = System.String.Concat(string, ".json") //(String str0, String str1)

		System.Boolean boolean = System.IO.File.Exists(string2) //(String path)

		if (boolean == False)

		    System.String string3 = System.String.Concat("Localization Path: ", string2, " does not exist! Changing to default!") //(String str0, String str1, String str2)
		    StunLocalization.LocalizationSettings _Settings = StunLocalization.Localization._Settings

		    if (_Settings != 0)

		        _Settings.Invoke(string3) //(T obj)
		    endif
            
		      = .
		      = .

		    System.String string4 = System.String.Concat()

		    System.String string5 = System.IO.Path.Combine(string3, string4) //(String path1, String path2)

		    System.Boolean boolean2 = System.IO.File.Exists(string5) //(String path)

		    if (boolean2 != False)
                goto INSN_18258A488
            endif

		    System.String string6 = System.String.Concat("Default Localization Path: ", string5, " does not exist!") //(String str0, String str1, String str2)

		    StunLocalization.Localization.LogError(string6) //(String error)
		endif
        

		System.String fullPath = System.IO.Path.GetFullPath(string2) //(String path)
		return fullPath



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void LoadLocalization(System.String filePath)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<StunLocalization.LocalizationCode> list = new System.Collections.Generic.List`1<StunLocalization.LocalizationCode>()

		list..ctor()
		  = .

		if (constant23 != 0)

		    System.Collections.Generic.List`1<StunLocalization.LocalizationCode> list2 = .Invoke()
		endif
        

		System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> dictionary = StunLocalization.LocalizationIO.ImportJson(filePath, list) //(String fileName, List`1& codes)

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_18258B10B
        endif

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_18258B05E
        endif
		  = local1.

		if ( != 2)
            goto INSN_18258B033
        endif
		System.Int32 1 = 1

		System.String string = boolean2.Insert(1, " ") //(Int32 startIndex, String value)
		  = local1.

		System.String string2 = getEnumeratorRetType.Replace(string, " ") //(String oldValue, String newValue)
		  = local1.

		INSN_18258B033:
		  = local1.

		System.String string3 = string2.Replace(string2, " ") //(String oldValue, String newValue)

		INSN_18258B05E:
		local2 += 1

		.Dispose()

		if (constant53 != 0)
            goto INSN_18258B1EC
        endif

		if (local2 == 0)
            goto INSN_18258B0CE
        endif
		System.Int32 -1 = 4294967295

		INSN_18258B0CE:
		System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> _LocalizedStrings = StunLocalization.Localization._LocalizedStrings

		_LocalizedStrings.set_Item()

		INSN_18258B10B:

		.Dispose()

		if (constant65 != 0)
            goto INSN_18258B201
        endif
		System.Action onLocalizationLoaded = StunLocalization.Localization.OnLocalizationLoaded

		if (onLocalizationLoaded == 0)
            goto INSN_18258B155
        endif

		onLocalizationLoaded.Invoke()

		INSN_18258B155:
		System.Int32 Version = StunLocalization.Localization.<Version>k__BackingField
		System.Int32 local28 = Version + 1
		StunLocalization.Localization.<Version>k__BackingField = local28
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18258B1EC:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18258B201:



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void Log(System.String log)
		  = .

		if (Localization != 0)

		    .Invoke(log) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void LogError(System.String error)
		StunLocalization.LocalizationSettings _Settings = StunLocalization.Localization._Settings

		if (_Settings != 0)

		    _Settings.Invoke(error) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Void LogWarning(System.String warning)
		  = .

		if (Localization != 0)

		    .Invoke(warning) //(T obj)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Collections.Generic.IEnumerable`1<ProjectM.AssetGuid> GetKeys()
		System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> _LocalizedStrings = StunLocalization.Localization._LocalizedStrings

		System.Collections.Generic.Dictionary`2/KeyCollection<ProjectM.AssetGuid,System.String> keys = _LocalizedStrings.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Collections.Generic.IEnumerable`1<System.String> GetValues()
		System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> _LocalizedStrings = StunLocalization.Localization._LocalizedStrings

		System.Collections.Generic.Dictionary`2/ValueCollection<ProjectM.AssetGuid,System.String> values = _LocalizedStrings.Values
		return values
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.String Get(StunLocalization.LocalizationKey key, System.Boolean logIfNotExists)

		System.String string = StunLocalization.Localization.Get()
		return string



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.String Get(ProjectM.AssetGuid guid, System.Boolean logIfNotExists)
		System.String empty = System.String.Empty
		  = .

		if ( != 0)

		    .Invoke()
		endif
        
		System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> _LocalizedStrings = StunLocalization.Localization._LocalizedStrings

		if (_LocalizedStrings == 0)
            goto INSN_18258A6F2
        endif

		System.Boolean boolean = _LocalizedStrings.TryGetValue()

		if (boolean != False)
            goto INSN_18258A7DB
        endif

		INSN_18258A6F2:

		[instruction error - managed method being called is null]

		System.Boolean boolean2 = ProjectM.AssetGuid.op_Inequality()

		if (boolean2 == False)
            goto INSN_18258A743
        endif

		System.String string = guid.ToString()

		INSN_18258A743:

		if (logIfNotExists == False)
            goto INSN_18258A7E3
        endif

		System.String string2 = guid.ToString()
		ulong local15 = 0

		System.String stackTrace = System.Environment.StackTrace

		System.String string3 = System.String.Concat("Could not find localization key! Key doesnt seem to exist: ", string2, " StackTrace: ", stackTrace) //(String str0, String str1, String str2, String str3)
		StunLocalization.LocalizationSettings _Settings = StunLocalization.Localization._Settings

		if (_Settings == 0)
            goto INSN_18258A7DB
        endif

		_Settings.Invoke(string3) //(T obj)

		INSN_18258A7DB:

		INSN_18258A7E3:
		return string



	Generated Pseudocode:

	Declaring Type: StunLocalization.Localization
	static System.Boolean HasKey(ProjectM.AssetGuid guid)

		[instruction error - managed method being called is null]

		System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid,System.String> _LocalizedStrings = StunLocalization.Localization._LocalizedStrings

		    if (_LocalizedStrings != 0)

		        System.Boolean boolean2 = _LocalizedStrings.ContainsKey()
		        return boolean2
		    endif
            
		    ulong local8 = 0
		    return local8


