Type: ModifiableBool


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean get_Value()
		System.Boolean _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Void set_Value(System.Boolean value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	static System.Boolean op_Implicit(ProjectM.ModifiableBool e)
		return e



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean GetBaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	static ProjectM.ModifiableBool Create(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, System.Boolean value)

		System.Boolean boolean = .HasComponent<ProjectM.BoolModificationBuffer>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.BoolModificationBuffer>()
		endif
        

		System.UInt16 newModifiableValueId = ProjectM.SharedModifiableFunctions.GetNewModifiableValueId()
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	static ProjectM.ModifiableBool ForceSet(System.Boolean value)
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.get_BaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Void ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.set_BaseValue(System.Boolean value)
		this._BaseValue = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.get_Value()
		System.Boolean _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Void ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.set_Value(System.Boolean value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.UInt16 ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.get_Id()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Void ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.set_Id(System.UInt16 value)
		this._Identifier = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Void ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.UpdateCalculatedValue(Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> modifications)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.ModificationData`1<System.Boolean>> dynamicBuffer = .Reinterpret<ProjectM.ModificationData`1<System.Boolean>>()
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    System.UInt16 _Identifier = this._Identifier

		    if ( == _Identifier)

		        if (constant20 == 0)
		        else

		            if (constant20 <= 5)
		            else

		                System.String string = System.String.Format()
		            endif
                    

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    this._Value = constant14
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	ProjectM.ModificationId ApplyModification(ProjectM.ModificationStructure modificationStructure, ProjectM.ModificationType modType, System.Boolean modValue, System.Int32 priority, Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> modifications, Unity.Entities.Entity self, Unity.Entities.Entity target)
		System.Int32 local8 = modType.value__
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStructure.ModificationReferences

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, System.Boolean modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, System.Boolean modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean ModifyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, System.Boolean modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean ModifyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, System.Boolean modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Void Set(System.Boolean newValue, Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> modifications)

		ProjectM.ModifiableFunctions`3.Set()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean ModifyModification(ProjectM.ModificationId id, System.Boolean modValue, Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> modifications)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean RemoveModification(ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> modifications)
		System.Int32 local3 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean RemoveModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Int32 GetModifiableId()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> GetOrAddModificationsBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.BoolModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.BoolModificationBuffer>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> buffer = .GetBuffer<ProjectM.BoolModificationBuffer>()
		endif
        
		this._BaseValue = constant13
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableBool
	System.Boolean Equals(ProjectM.ModifiableBool other)
		System.Boolean local2 = other == this._Value
		return local2


