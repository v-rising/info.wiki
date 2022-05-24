Type: InputContextsCollection


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InputContextsCollection
	static System.Void AddActionToCache(ProjectM.InputFlag flag, StunLocalization.LocalizationKey actionKey, System.Collections.Generic.List`1<InputContextEntry/Data> entries, System.Nullable`1<UnityEngine.Color> color, System.Nullable`1<System.Single> value)
		ulong local6 = 0
		ulong local7 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		inputSystem.GetKeyInputMap()

		if ( != local6)

		    T value = inputSystem.Value
		else
		    ulong local13 = 0

		    UnityEngine.Color white = UnityEngine.Color.white
		endif
        

		entries.Add(local13) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InputContextsCollection
	static System.Void AddErrorToCach(System.String errorText, System.Collections.Generic.List`1<ErrorContextEntry/Data> entries)

		entries.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InputContextsCollection
	System.Void .ctor()

		base..ctor()
		return


