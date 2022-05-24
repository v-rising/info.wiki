Type: BlendedMood


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.BlendedMood
	System.Void .ctor()

		base..ctor()
		System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> list = new System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent>()

		list..ctor(20) //(Int32 capacity)
		this.Components = list



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.BlendedMood
	System.Void Reset()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components = this.Components

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( != 0)
		        ulong local9 = 0

		        local2.SetAllOverridesTo(local9) //(Boolean state)
		    endif
            
		    local2. = 0
		endif
        

		.Dispose()

		if (local10 != 0)
            goto INSN_1847B49D1
        endif
		return
		throw new System.NullReferenceException()

		INSN_1847B49D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.BlendedMood
	System.Void SetDefaultProfile(UnityEngine.Rendering.VolumeStack stack, UnityEngine.Rendering.VolumeProfile profile)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components = this.Components

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		System.Type type = local3.GetType()

		UnityEngine.Rendering.VolumeComponent component = stack.GetComponent(type) //(Type type)

		ProjectM.Presentation.BlendedMood.CopyValuesFromComponent(component, local3) //(VolumeComponent sourceComponent, VolumeComponent destinationComponent)
		ulong local15 = 0

		.Dispose()

		if (local14 == 0)

		    .BlendProfiles()
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.BlendedMood
	static System.Void CopyValuesFromComponent(UnityEngine.Rendering.VolumeComponent sourceComponent, UnityEngine.Rendering.VolumeComponent destinationComponent)
		System.Collections.ObjectModel.ReadOnlyCollection`1<UnityEngine.Rendering.VolumeParameter> parameters = sourceComponent.<parameters>k__BackingField

		System.Int32 count = parameters.Count
		System.Collections.ObjectModel.ReadOnlyCollection`1<UnityEngine.Rendering.VolumeParameter> parameters2 = destinationComponent.<parameters>k__BackingField

		System.Int32 count2 = parameters2.Count

		if (count == count2)
		    System.Collections.ObjectModel.ReadOnlyCollection`1<UnityEngine.Rendering.VolumeParameter> parameters3 = sourceComponent.<parameters>k__BackingField

		    System.Int32 count3 = parameters3.Count
		    ulong local8 = 0

		    if (count3 > 0)
		        System.Collections.ObjectModel.ReadOnlyCollection`1<UnityEngine.Rendering.VolumeParameter> parameters4 = sourceComponent.<parameters>k__BackingField

		        UnityEngine.Rendering.VolumeParameter item = parameters4.Item
		        System.Collections.ObjectModel.ReadOnlyCollection`1<UnityEngine.Rendering.VolumeParameter> parameters5 = destinationComponent.<parameters>k__BackingField

		        UnityEngine.Rendering.VolumeParameter item2 = parameters5.Item

		        item2.InterpExposed(item2, item, 1) //(VolumeParameter from, VolumeParameter to, Single t)
		        local8 += 1
		    endif
            
		    return
		endif
        

		System.String string = System.String.Format("{0} and {1} has different amount of parameters. Shouldn't happen.", sourceComponent, destinationComponent) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.BlendedMood
	System.Void BlendProfiles(UnityEngine.Rendering.VolumeStack stack, System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components, System.Single interpFactor)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		System.Type type = local4.GetType()
		System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components = this.Components

		System.Type type2 = type.GetType()

		System.Boolean boolean2 = type2.Equals(type) //(Object obj)
		local5 += 1

		if (local5 == -1)

		    UnityEngine.ScriptableObject scriptableObject = UnityEngine.ScriptableObject.CreateInstance(type) //(Type type)
		    System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components2 = this.Components

		    components2.Add()
		    System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components3 = this.Components
		    ulong local22 = 0

		    scriptableObject.SetAllOverridesTo(local22) //(Boolean state)
		    scriptableObject. = 0

		    UnityEngine.Rendering.VolumeComponent component = .GetComponent(type) //(Type type)

		    ProjectM.Presentation.BlendedMood.CopyValuesFromComponent()
		endif
        
		System.Collections.Generic.List`1<UnityEngine.Rendering.VolumeComponent> components4 = this.Components

		System.TypeCode typeCode = local4.GetTypeCode()
		boolean2. = 1

		.Dispose()

		if (local28 != 0)
            goto INSN_1847B46F3
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1847B46F3:


