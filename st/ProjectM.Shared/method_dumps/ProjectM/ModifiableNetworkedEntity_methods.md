Type: ModifiableNetworkedEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	ProjectM.NetworkedEntity get_Value()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Void set_Value(ProjectM.NetworkedEntity value)
		System.Int32 version = value._Entity.Version
		this._Value._Entity.Version = version
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	static ProjectM.NetworkedEntity op_Implicit(ProjectM.ModifiableNetworkedEntity e)
		e. = 
		return e



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	ProjectM.NetworkedEntity GetBaseValue()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	static ProjectM.ModifiableNetworkedEntity Create(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity value)

		System.Boolean boolean = .HasComponent<ProjectM.NetworkedEntityModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.NetworkedEntityModificationBuffer>()
		endif
        
		ulong local5 = 0

		[instruction error - managed method being called is null]
		  = local5.

		[instruction error - managed method being called is null]
		  = local5.

		System.UInt16 newModifiableValueId = ProjectM.SharedModifiableFunctions.GetNewModifiableValueId()
		entity.Index = 0
		entity. = newModifiableValueId
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	static ProjectM.ModifiableNetworkedEntity ForceSet(Unity.Entities.Entity baseValue, Unity.Entities.Entity value)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		baseValue.Index = 0
		baseValue. = 0
		return baseValue



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	static ProjectM.ModifiableNetworkedEntity ForceSet(ProjectM.NetworkedEntity value)
		value._WaitingForSync = 0
		value. = 0
		return value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	ProjectM.NetworkedEntity ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.get_BaseValue()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Void ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.set_BaseValue(ProjectM.NetworkedEntity value)
		System.Int32 version = value._Entity.Version
		this. = version
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	ProjectM.NetworkedEntity ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.get_Value()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Void ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.set_Value(ProjectM.NetworkedEntity value)
		System.Int32 version = value._Entity.Version
		this._Value._Entity.Version = version
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.UInt16 ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.get_Id()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Void ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.set_Id(System.UInt16 value)
		this._Identifier = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Void ProjectM.IModifiable<ProjectM.NetworkedEntity,ProjectM.NetworkedEntityModificationBuffer>.UpdateCalculatedValue(Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> modifications)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.ModificationData`1<ProjectM.NetworkedEntity>> dynamicBuffer = .Reinterpret<ProjectM.ModificationData`1<ProjectM.NetworkedEntity>>()
		  = this.
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    System.UInt16 _Identifier = this._Identifier
		      = .

		    if (constant18 == _Identifier)

		        if (constant19 == 0)
		              = .
		              = .
		        else

		            if (constant19 <= 5)
		            else

		                System.String string = System.String.Format()
		            endif
                    

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    this._Value._Entity.Version = 
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	ProjectM.ModificationId ApplyModification(ProjectM.ModificationStructure modificationStructure, ProjectM.ModificationType modType, ProjectM.NetworkedEntity modValue, System.Int32 priority, Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> modifications, Unity.Entities.Entity self, Unity.Entities.Entity target)
		System.Int32 local8 = modType.value__
		System.Int32 version = modValue._Entity.Version
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStructure.ModificationReferences

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, ProjectM.NetworkedEntity modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Boolean ModifyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, ProjectM.NetworkedEntity modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, ProjectM.NetworkedEntity modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Boolean ModifyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, ProjectM.NetworkedEntity modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Void Set(ProjectM.NetworkedEntity newValue, Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> modifications)
		System.Int32 version = newValue._Entity.Version

		ProjectM.ModifiableFunctions`3.Set()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Boolean ModifyModification(ProjectM.ModificationId id, ProjectM.NetworkedEntity modValue, Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> modifications)
		System.Int32 local4 = id.Id
		System.Int32 version = modValue._Entity.Version

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Boolean RemoveModification(ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> modifications)
		System.Int32 local3 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Boolean RemoveModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	System.Int32 GetModifiableId()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableNetworkedEntity
	Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> GetOrAddModificationsBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.NetworkedEntityModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.NetworkedEntityModificationBuffer>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> buffer = .GetBuffer<ProjectM.NetworkedEntityModificationBuffer>()
		endif
        
		this._BaseValue = constant13
		return this


