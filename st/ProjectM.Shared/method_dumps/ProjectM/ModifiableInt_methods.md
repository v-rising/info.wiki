Type: ModifiableInt


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Int32 get_Value()
		System.Int32 _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Void set_Value(System.Int32 value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Int32 GetBaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	static System.Int32 op_Implicit(ProjectM.ModifiableInt e)
		System.Int32 _Value = e._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	static ProjectM.ModifiableInt Create(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, System.Int32 value)

		System.Boolean boolean = .HasComponent<ProjectM.IntModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.IntModificationBuffer>()
		endif
        
		ulong local5 = 0

		System.UInt16 newModifiableValueId = ProjectM.SharedModifiableFunctions.GetNewModifiableValueId()
		entity. = newModifiableValueId
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	static ProjectM.ModifiableInt ForceSet(System.Int32 value)
		value. = 0
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Int32 ProjectM.IModifiable<System.Int32,ProjectM.IntModificationBuffer>.get_BaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Void ProjectM.IModifiable<System.Int32,ProjectM.IntModificationBuffer>.set_BaseValue(System.Int32 value)
		this._BaseValue = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Int32 ProjectM.IModifiable<System.Int32,ProjectM.IntModificationBuffer>.get_Value()
		System.Int32 _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Void ProjectM.IModifiable<System.Int32,ProjectM.IntModificationBuffer>.set_Value(System.Int32 value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.UInt16 ProjectM.IModifiable<System.Int32,ProjectM.IntModificationBuffer>.get_Id()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Void ProjectM.IModifiable<System.Int32,ProjectM.IntModificationBuffer>.set_Id(System.UInt16 value)
		this._Identifier = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Void ProjectM.IModifiable<System.Int32,ProjectM.IntModificationBuffer>.UpdateCalculatedValue(Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> modifications)

		Unity.Entities.DynamicBuffer`1<ProjectM.ModificationData`1<System.Int32>> dynamicBuffer = .Reinterpret<ProjectM.ModificationData`1<System.Int32>>()
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    System.UInt16 _Identifier = this._Identifier

		    if (constant18 <= 6)
		         += constant15
		        item += item
		        T local8 = item * item
		        local8 += item
		        local8 += constant18
		         += item
		    else

		        System.String string = System.String.Format()

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    local4 += 1

		    System.Int32 length2 = string.Length
		endif
        
		this._Value = constant11
		return
		 += length
		 += length
		 += length



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	ProjectM.ModificationId ApplyModification(ProjectM.ModificationStructure modificationStructure, ProjectM.ModificationType modType, System.Int32 modValue, System.Int32 priority, Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> modifications, Unity.Entities.Entity self, Unity.Entities.Entity target)
		System.Int32 local8 = modType.value__
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStructure.ModificationReferences

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, System.Int32 modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Boolean ModifyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, System.Int32 modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, System.Int32 modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Boolean ModifyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, System.Int32 modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Void Set(System.Int32 newValue, Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> modifications)

		ProjectM.ModifiableFunctions`3.Set()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Boolean ModifyModification(ProjectM.ModificationId id, System.Int32 modValue, Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> modifications)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Boolean RemoveModification(ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> modifications)
		System.Int32 local3 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Boolean RemoveModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Int32 GetModifiableId()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> GetOrAddModificationsBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.IntModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.IntModificationBuffer>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> buffer = .GetBuffer<ProjectM.IntModificationBuffer>()
		endif
        
		this._BaseValue = constant13
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableInt
	System.Boolean Equals(ProjectM.ModifiableInt other)
		System.Int32 _Value = this._Value
		System.Boolean local3 = other._Value == _Value
		return local3


