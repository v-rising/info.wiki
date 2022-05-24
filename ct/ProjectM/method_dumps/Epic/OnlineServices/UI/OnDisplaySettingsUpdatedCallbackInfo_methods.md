Type: OnDisplaySettingsUpdatedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Boolean get_IsVisible()
		System.Boolean IsVisible = this.<IsVisible>k__BackingField
		return IsVisible



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Void set_IsVisible(System.Boolean value)
		this.<IsVisible>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Boolean get_IsExclusiveInput()
		System.Boolean IsExclusiveInput = this.<IsExclusiveInput>k__BackingField
		return IsExclusiveInput



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Void set_IsExclusiveInput(System.Boolean value)
		this.<IsExclusiveInput>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsVisible>k__BackingField = local9

		    T value3 = .Value

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<IsExclusiveInput>k__BackingField = local14
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_18365766B
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnDisplaySettingsUpdatedCallbackInfoInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<IsVisible>k__BackingField = boolean2

		T value3 = .Value

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<IsExclusiveInput>k__BackingField = boolean3
		return

		INSN_18365766B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UI.OnDisplaySettingsUpdatedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


