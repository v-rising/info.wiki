Type: ModifiablePrefabGUID


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	ProjectM.PrefabGUID get_Value()
		ProjectM.PrefabGUID _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Void set_Value(ProjectM.PrefabGUID value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	ProjectM.PrefabGUID GetBaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	static ProjectM.PrefabGUID op_Implicit(ProjectM.ModifiablePrefabGUID e)
		ProjectM.PrefabGUID _Value = e._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	static ProjectM.ModifiablePrefabGUID Create(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID value)

		System.Boolean boolean = .HasComponent<ProjectM.PrefabGUIDModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.PrefabGUIDModificationBuffer>()
		endif
        
		ulong local5 = 0

		System.UInt16 newModifiableValueId = ProjectM.SharedModifiableFunctions.GetNewModifiableValueId()
		entity. = newModifiableValueId
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	static ProjectM.ModifiablePrefabGUID ForceSet(ProjectM.PrefabGUID value)
		value. = 0
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	ProjectM.PrefabGUID ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.get_BaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Void ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.set_BaseValue(ProjectM.PrefabGUID value)
		this._BaseValue = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	ProjectM.PrefabGUID ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.get_Value()
		ProjectM.PrefabGUID _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Void ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.set_Value(ProjectM.PrefabGUID value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.UInt16 ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.get_Id()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Void ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.set_Id(System.UInt16 value)
		this._Identifier = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Void ProjectM.IModifiable<ProjectM.PrefabGUID,ProjectM.PrefabGUIDModificationBuffer>.UpdateCalculatedValue(Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> modifications)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.ModificationData`1<ProjectM.PrefabGUID>> dynamicBuffer = .Reinterpret<ProjectM.ModificationData`1<ProjectM.PrefabGUID>>()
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

	Declaring Type: ProjectM.ModifiablePrefabGUID
	ProjectM.ModificationId ApplyModification(ProjectM.ModificationStructure modificationStructure, ProjectM.ModificationType modType, ProjectM.PrefabGUID modValue, System.Int32 priority, Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> modifications, Unity.Entities.Entity self, Unity.Entities.Entity target)
		System.Int32 local8 = modValue.GuidHash
		System.Int32 local9 = modType.value__
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStructure.ModificationReferences

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, ProjectM.PrefabGUID modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Boolean ModifyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, ProjectM.PrefabGUID modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, ProjectM.PrefabGUID modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Boolean ModifyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, ProjectM.PrefabGUID modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Void Set(ProjectM.PrefabGUID newValue, Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> modifications)
		System.Int32 local3 = newValue.GuidHash

		ProjectM.ModifiableFunctions`3.Set()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Boolean ModifyModification(ProjectM.ModificationId id, ProjectM.PrefabGUID modValue, Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> modifications)
		System.Int32 local4 = modValue.GuidHash
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Boolean RemoveModification(ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> modifications)
		System.Int32 local3 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Boolean RemoveModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Int32 GetModifiableId()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> GetOrAddModificationsBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.PrefabGUIDModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.PrefabGUIDModificationBuffer>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> buffer = .GetBuffer<ProjectM.PrefabGUIDModificationBuffer>()
		endif
        
		this._BaseValue = constant13
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiablePrefabGUID
	System.Boolean Equals(ProjectM.ModifiablePrefabGUID other)
		ProjectM.PrefabGUID _Value = this._Value
		ProjectM.PrefabGUID _Value2 = other._Value

		System.Boolean boolean = ProjectM.PrefabGUID.op_Equality(_Value2, _Value) //(PrefabGUID guid1, PrefabGUID guid2)
		return boolean


