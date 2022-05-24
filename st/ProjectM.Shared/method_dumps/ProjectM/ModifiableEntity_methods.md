Type: ModifiableEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	Unity.Entities.Entity get_Value()
		Unity.Entities.Entity _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Void set_Value(Unity.Entities.Entity value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	Unity.Entities.Entity GetBaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	static ProjectM.ModifiableEntity Create(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity value)

		System.Boolean boolean = .HasComponent<ProjectM.EntityModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.EntityModificationBuffer>()
		endif
        
		ulong local5 = 0

		System.UInt16 newModifiableValueId = ProjectM.SharedModifiableFunctions.GetNewModifiableValueId()
		entity.Index = il2cppMethodInfo
		entity. = newModifiableValueId
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	static ProjectM.ModifiableEntity ForceSet(Unity.Entities.Entity baseValue, Unity.Entities.Entity value)
		baseValue.Index = value
		baseValue. = 0
		return baseValue



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	Unity.Entities.Entity ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.get_BaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Void ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.set_BaseValue(Unity.Entities.Entity value)
		this._BaseValue = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	Unity.Entities.Entity ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.get_Value()
		Unity.Entities.Entity _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Void ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.set_Value(Unity.Entities.Entity value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.UInt16 ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.get_Id()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Void ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.set_Id(System.UInt16 value)
		this._Identifier = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Void ProjectM.IModifiable<Unity.Entities.Entity,ProjectM.EntityModificationBuffer>.UpdateCalculatedValue(Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer> modifications)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.ModificationData`1<Unity.Entities.Entity>> dynamicBuffer = .Reinterpret<ProjectM.ModificationData`1<Unity.Entities.Entity>>()
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    System.UInt16 _Identifier = this._Identifier
		      = .

		    if (constant18 == _Identifier)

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

	Declaring Type: ProjectM.ModifiableEntity
	ProjectM.ModificationId ApplyModification(ProjectM.ModificationStructure modificationStructure, ProjectM.ModificationType modType, Unity.Entities.Entity modValue, System.Int32 priority, Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer> modifications, Unity.Entities.Entity self, Unity.Entities.Entity target)
		System.Int32 local8 = modType.value__
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStructure.ModificationReferences

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, Unity.Entities.Entity modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Boolean ModifyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, Unity.Entities.Entity modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, Unity.Entities.Entity modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Boolean ModifyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, Unity.Entities.Entity modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Void Set(Unity.Entities.Entity newValue, Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer> modifications)

		ProjectM.ModifiableFunctions`3.Set()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Boolean ModifyModification(ProjectM.ModificationId id, Unity.Entities.Entity modValue, Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer> modifications)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Boolean RemoveModification(ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer> modifications)
		System.Int32 local3 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Boolean RemoveModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Int32 GetModifiableId()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer> GetOrAddModificationsBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.EntityModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.EntityModificationBuffer>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.EntityModificationBuffer> buffer = .GetBuffer<ProjectM.EntityModificationBuffer>()
		endif
        
		this._BaseValue = constant13
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	static Unity.Entities.Entity op_Implicit(ProjectM.ModifiableEntity e)
		Unity.Entities.Entity _Value = e._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	static System.Boolean op_Equality(ProjectM.ModifiableEntity a, ProjectM.ModifiableEntity b)

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	static System.Boolean op_Inequality(ProjectM.ModifiableEntity a, ProjectM.ModifiableEntity b)

		[instruction error - managed method being called is null]
		System.Boolean local5 =  == 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Boolean Equals(System.Object o)
		System.UInt16 _Identifier = this._Identifier

		System.Boolean boolean = Equality.StandardEquals<ProjectM.ModifiableEntity>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Int32 GetHashCode()
		Unity.Entities.Entity _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableEntity
	System.Boolean Equals(ProjectM.ModifiableEntity other)
		Unity.Entities.Entity _Value = this._Value
		Unity.Entities.Entity _Value2 = other._Value

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(_Value2, _Value) //(Entity lhs, Entity rhs)
		return boolean


