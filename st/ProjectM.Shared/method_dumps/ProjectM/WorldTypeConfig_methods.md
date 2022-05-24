Type: WorldTypeConfig


	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Collections.Generic.IEnumerable`1<System.Type> get_AdditionalSystems()
		System.Collections.Generic.HashSet`1<System.Type> _AdditionalSystems = this._AdditionalSystems
		return _AdditionalSystems



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Collections.Generic.IEnumerable`1<System.Type> get_ExcludedSystems()
		System.Collections.Generic.HashSet`1<System.Type> _ExcludedSystems = this._ExcludedSystems
		return _ExcludedSystems



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Collections.Generic.IEnumerable`1<System.Type> get_DisabledSystems()
		System.Collections.Generic.HashSet`1<System.Type> _DisabledSystems = this._DisabledSystems
		return _DisabledSystems



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void IncludeInternalSystem(System.Reflection.Assembly assembly, System.String typeName)
		ulong local3 = 0

		System.Boolean boolean = this.TryFindType(assembly, typeName, local3) //(Assembly assembly, String typeName, Type& type)

		if (boolean != False)

		    this.IncludeSystem(local3) //(Type type)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void ExcludeInternalSystem(System.Reflection.Assembly assembly, System.String typeName)
		ulong local3 = 0

		System.Boolean boolean = this.TryFindType(assembly, typeName, local3) //(Assembly assembly, String typeName, Type& type)

		if (boolean != False)

		    this.ExcludeSystem(local3) //(Type type)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void DisableInternalSystem(System.Reflection.Assembly assembly, System.String typeName)
		ulong local3 = 0

		System.Boolean boolean = this.TryFindType(assembly, typeName, local3) //(Assembly assembly, String typeName, Type& type)

		if (boolean != False)

		    this.DisableSystem(local3) //(Type type)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void IncludeSystem()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		this.IncludeSystem(typeFromHandle) //(Type type)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void ExcludeSystem()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		this.ExcludeSystem(typeFromHandle) //(Type type)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void DisableSystem()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		this.DisableSystem(typeFromHandle) //(Type type)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void IncludeSystem(System.String typeStr)

		this.IncludeSystem()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void ExcludeSystem(System.String typeStr)

		this.ExcludeSystem()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void DisableSystem(System.String typeStr)

		this.DisableSystem()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void IncludeSystem(System.Type type)
		ulong local3 = 0

		System.Boolean boolean = type.Equals(local3) //(Object obj)
		System.Collections.Generic.HashSet`1<System.Type> _AdditionalSystems = this._AdditionalSystems

		System.Boolean boolean2 = _AdditionalSystems.Add(type) //(T item)
		return

		System.Type type = .GetType()

		System.String name = type.Name

		System.String string = System.String.Concat(name, ".IncludeSystem: Tried to include null type.") //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void ExcludeSystem(System.Type type)
		ulong local3 = 0

		System.Boolean boolean = type.Equals(local3) //(Object obj)
		System.Collections.Generic.HashSet`1<System.Type> _ExcludedSystems = this._ExcludedSystems

		System.Boolean boolean2 = _ExcludedSystems.Add(type) //(T item)
		return

		System.Type type = .GetType()

		System.String name = type.Name

		System.String string = System.String.Concat(name, ".ExcludeSystem: Tried to exclude null type.") //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void DisableSystem(System.Type type)
		ulong local3 = 0

		System.Boolean boolean = type.Equals(local3) //(Object obj)
		System.Collections.Generic.HashSet`1<System.Type> _DisabledSystems = this._DisabledSystems

		System.Boolean boolean2 = _DisabledSystems.Add(type) //(T item)
		return

		System.Type type = .GetType()

		System.String name = type.Name

		System.String string = System.String.Concat(name, ".DisableSystem: Tried to disable null type.") //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Boolean TryFindType(System.Reflection.Assembly assembly, System.String typeName, System.Type& type)

		if (assembly != 0)

		    System.Type type = assembly.GetType(typeName) //(String name)
		else
		    ulong local6 = 0
		endif
        
		type. = local6

		[instruction error - managed method being called is null]

		if (local6 != 0)
            goto INSN_1807936D0
        endif
		System.String[] local9 = new System.String[5]

		System.Type type2 = base.GetType()

		System.String name = type2.Name

		if (name == 0)
            goto INSN_18079355F
        endif

		if (name == 0)
            goto INSN_180793942
        endif

		INSN_18079355F:
		local9[0] = name

		if (".TryFindType - Failed to find type of name '" == 0)
            goto INSN_1807935A3
        endif

		if (".TryFindType - Failed to find type of name '" == 0)
            goto INSN_180793961
        endif

		INSN_1807935A3:
		local9[1] = ".TryFindType - Failed to find type of name '"

		if (typeName == 0)
            goto INSN_1807935D9
        endif

		if (".TryFindType - Failed to find type of name '" == 0)
            goto INSN_18079397F
        endif

		INSN_1807935D9:
		local9[2] = typeName

		if ("' in WorldConfig of type " == 0)
            goto INSN_18079361D
        endif

		if ("' in WorldConfig of type " == 0)
            goto INSN_18079399D
        endif

		INSN_18079361D:
		local9[3] = "' in WorldConfig of type "

		System.Type type3 = base.GetType()

		System.String name2 = type3.Name

		if (name2 == 0)
            goto INSN_18079367C
        endif

		if (name2 == 0)
            goto INSN_1807939BB
        endif

		INSN_18079367C:
		local9[4] = name2

		System.String string = System.String.Concat(local9) //(String[] values)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_1807936D0:
		return True
		System.String[] local21 = new System.String[7]

		System.Type type4 = .GetType()

		System.String name3 = type4.Name
		local21[0] = name3
		local21[1] = ".TryFindType - Failed to find type of name '"
		local21[2] = constant76
		local21[3] = "' in WorldConfig of type "

		System.Type type5 = .GetType()

		System.String name4 = type5.Name
		local21[4] = name4
		local21[5] = "
        Exception: "
		local21[6] = "
        Exception: "

		System.String string2 = System.String.Concat(local21) //(String[] values)

		UnityEngine.Debug.LogError(string2) //(Object message)
		ulong local31 = 0
		return local31
		throw new System.NullReferenceException()

		INSN_180793942:
		throw new System.IndexOutOfRangeException()

		INSN_180793961:
		throw new System.IndexOutOfRangeException()

		INSN_18079397F:
		throw new System.IndexOutOfRangeException()

		INSN_18079399D:
		throw new System.IndexOutOfRangeException()

		INSN_1807939BB:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.WorldTypeConfig
	System.Void .ctor()
		System.Collections.Generic.HashSet`1<System.Type> hashSet = new System.Collections.Generic.HashSet`1<System.Type>()

		hashSet..ctor()
		this._AdditionalSystems = hashSet
		System.Collections.Generic.HashSet`1<System.Type> hashSet2 = new System.Collections.Generic.HashSet`1<System.Type>()

		hashSet2..ctor()
		this._ExcludedSystems = hashSet2
		System.Collections.Generic.HashSet`1<System.Type> hashSet3 = new System.Collections.Generic.HashSet`1<System.Type>()

		hashSet3..ctor()
		this._DisabledSystems = hashSet3

		base..ctor()
		return


