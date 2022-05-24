Type: NetworkSnapshotUtils


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils
	static System.Type GetType_NetworkSnapshotTypes()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils
	static System.Type GetType_NetworkedComponentConversion()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils
	static System.Boolean TryGetDelegateField(System.Type type, System.String delegateFieldName, TDelegate& function)
		ulong local4 = 0

		System.Boolean boolean = type.Equals(local4) //(Object obj)

		if (boolean == False)

		    System.Reflection.FieldInfo field = type.GetField(delegateFieldName, 24) //(String name, BindingFlags bindingAttr)
		    ulong local8 = 0

		    System.Boolean boolean2 = System.Reflection.FieldInfo.op_Equality(field, local8) //(FieldInfo left, FieldInfo right)

		    if (boolean2 == False)
		        ulong local10 = 0

		        System.Object value = field.GetValue(local10) //(Object obj)

		        if (value == 0)
		        else

		            if (value == 0)
                        goto INSN_1838FAAC6
                    endif
		        endif
                
		        function. = value

		        if (value == 0)
                    goto INSN_1838FAA7A
                endif

		        if (value == 0)
                    goto INSN_1838FAABA
                endif

		        INSN_1838FAA7A:

		        System.Boolean boolean3 = System.Delegate.op_Inequality()
		        return boolean3
		    endif
            
		    ulong local16 = 0
		    function. = local16
		    throw new System.NullReferenceException()

		    INSN_1838FAAC6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils
	static System.Boolean TryGetNameFromType(ProjectM.Network.NetworkSnapshotType type, System.String& name)
		ulong local2 = 0

		System.Type type_NetworkSnapshotTypes = ProjectM.Network.NetworkSnapshotUtils.GetType_NetworkSnapshotTypes()

		System.Boolean boolean = ProjectM.Network.NetworkSnapshotUtils.TryGetDelegateField<ProjectM.Network.NetworkSnapshotUtils/TryGetNameFromTypeDelegate>()

		if (boolean != False)

		    System.Boolean boolean2 = local3.Invoke(type, name) //(NetworkSnapshotType type, String& name)
		    return boolean2
		endif
        

		UnityEngine.Debug.LogError("Failed to find function TryGetNameFromType in type NetworkSnapshotTypes") //(Object message)
		ulong local10 = 0
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils
	static System.Boolean TryGetNameFromType(System.String name, ProjectM.Network.NetworkSnapshotType& type)
		ulong local2 = 0
		ulong local3 = 0

		System.Type type_NetworkSnapshotTypes = ProjectM.Network.NetworkSnapshotUtils.GetType_NetworkSnapshotTypes()

		System.Boolean boolean = ProjectM.Network.NetworkSnapshotUtils.TryGetDelegateField<ProjectM.Network.NetworkSnapshotUtils/TryGetTypeFromNameDelegate>(type_NetworkSnapshotTypes, "TryGetNameFromType", local2) //(Type type, String delegateFieldName, TDelegate& function)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		    return boolean
		endif
        

		UnityEngine.Debug.LogError("Failed to find function TryGetNameFromType in type NetworkSnapshotTypes") //(Object message)
		type.Value = local2
		ulong local8 = 0
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils
	static System.Boolean TryFindMatchingSnapshot(ProjectM.NetworkSnapshotIdentifier snapshotIdentifier, ProjectM.Network.NetworkSnapshotData& snapshotData)
		ulong local2 = 0

		System.Type type_NetworkSnapshotTypes = ProjectM.Network.NetworkSnapshotUtils.GetType_NetworkSnapshotTypes()

		System.Boolean boolean = ProjectM.Network.NetworkSnapshotUtils.TryGetDelegateField<ProjectM.Network.NetworkSnapshotUtils/TryFindMatchingSnapshotDelegate>()

		if (boolean != False)

		    [instruction error - managed method being called is null]
		    return boolean
		endif
        

		UnityEngine.Debug.LogError("Failed to find function TryFindMatchingSnapshot in type NetworkSnapshotTypes") //(Object message)
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils
	static System.Boolean TryAttachSnapshot(Unity.Entities.Entity entity, ProjectM.Network.NetworkSnapshotType snapshotType, Unity.Entities.EntityManager entityManager, Unity.Entities.EntityCommandBuffer entityCommandBuffer, System.Boolean isServerWorld)

		System.Boolean boolean = ProjectM.Network.NetworkSnapshotUtils.TryGetDelegateField<ProjectM.Network.NetworkSnapshotUtils/TryAttachSnapshotComponentsDelegate>()

		if (boolean != False)

		    System.Boolean boolean2 = local5.Invoke()
		else

		    UnityEngine.Debug.LogError("Failed to find function TryAttachSnapshot in type NetworkedComponentConversion") //(Object message)
		    ulong local13 = 0
		endif
        
		return local13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkSnapshotUtils
	static System.Void ValidateComponentSizes()


