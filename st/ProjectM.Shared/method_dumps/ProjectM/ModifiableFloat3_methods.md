Type: ModifiableFloat3


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	Unity.Mathematics.float3 get_Value()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Void set_Value(Unity.Mathematics.float3 value)
		System.Single single = value.z
		this._Value.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	Unity.Mathematics.float3 GetBaseValue()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	static ProjectM.ModifiableFloat3 Create(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, Unity.Mathematics.float3 value)

		System.Boolean boolean = .HasComponent<ProjectM.Float3ModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.Float3ModificationBuffer>()
		endif
        
		ulong local5 = 0

		System.UInt16 newModifiableValueId = ProjectM.SharedModifiableFunctions.GetNewModifiableValueId()
		entity.Index = 0
		entity. = newModifiableValueId
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	static ProjectM.ModifiableFloat3 ForceSet(Unity.Mathematics.float3 baseValue, Unity.Mathematics.float3 value)
		System.Single single = value.z
		baseValue.x = 0
		baseValue. = 0
		return baseValue



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	Unity.Mathematics.float3 ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.get_BaseValue()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Void ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.set_BaseValue(Unity.Mathematics.float3 value)
		System.Single single = value.z
		this. = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	Unity.Mathematics.float3 ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.get_Value()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Void ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.set_Value(Unity.Mathematics.float3 value)
		System.Single single = value.z
		this._Value.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.UInt16 ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.get_Id()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Void ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.set_Id(System.UInt16 value)
		this._Identifier = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Void ProjectM.IModifiable<Unity.Mathematics.float3,ProjectM.Float3ModificationBuffer>.UpdateCalculatedValue(Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> modifications)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.ModificationData`1<Unity.Mathematics.float3>> dynamicBuffer = .Reinterpret<ProjectM.ModificationData`1<Unity.Mathematics.float3>>()
		  = this.
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    System.UInt16 _Identifier = this._Identifier
		      = .

		    if (constant12 == _Identifier)
		          = .

		        if (constant22 <= 6)
		             += constant16
		              = .
		              = .

		            [instruction error - managed method being called is null]

		            if (constant22 == 0)

		                if (constant25 > constant26)
		                endif
                        
		            endif
                    

		            [instruction error - managed method being called is null]

		            if (constant22 != 0)
                        goto INSN_180DBEC5E
                    endif

		            if ( <= constant28)
                        goto INSN_180DBEC62
                    endif

		            INSN_180DBEC5E:

		            INSN_180DBEC62:

		            [instruction error - managed method being called is null]

		            if (constant22 != 0)
                        goto INSN_180DBEC80
                    endif

		            if ( <= constant30)
                        goto INSN_180DBEC83
                    endif

		            INSN_180DBEC80:

		            INSN_180DBEC83:

		            [instruction error - managed method being called is null]

		            if (constant22 != 0)
                        goto INSN_180DBECCD
                    endif

		            if (constant33 <= constant32)
                        goto INSN_180DBECD0
                    endif

		            INSN_180DBECCD:

		            INSN_180DBECD0:

		            [instruction error - managed method being called is null]

		            if (constant22 != 0)
                        goto INSN_180DBECF1
                    endif

		            if (constant35 <= constant28)
                        goto INSN_180DBECF5
                    endif

		            INSN_180DBECF1:

		            INSN_180DBECF5:

		            [instruction error - managed method being called is null]

		            if (constant22 != 0)
                        goto INSN_180DBED13
                    endif

		            if (constant37 <= constant30)
                        goto INSN_180DBED16
                    endif

		            INSN_180DBED13:

		            INSN_180DBED16:
		              = .
		              = .
		              =  * .
		              =  * .
		              =  * .
		              = .
		              = .
		              = .
		        else

		            System.String string = System.String.Format()

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    this._Value.z = 
		    return
		     -= get_Length



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	ProjectM.ModificationId ApplyModification(ProjectM.ModificationStructure modificationStructure, ProjectM.ModificationType modType, Unity.Mathematics.float3 modValue, System.Int32 priority, Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> modifications, Unity.Entities.Entity self, Unity.Entities.Entity target)
		System.Int32 local8 = modType.value__
		System.Single single = modValue.z
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStructure.ModificationReferences

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, Unity.Mathematics.float3 modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Boolean ModifyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, Unity.Mathematics.float3 modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, Unity.Mathematics.float3 modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Boolean ModifyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, Unity.Mathematics.float3 modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Void Set(Unity.Mathematics.float3 newValue, Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> modifications)
		System.Single single = newValue.z

		ProjectM.ModifiableFunctions`3.Set()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Boolean ModifyModification(ProjectM.ModificationId id, Unity.Mathematics.float3 modValue, Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> modifications)
		System.Int32 local4 = id.Id
		System.Single single = modValue.z

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Boolean RemoveModification(ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> modifications)
		System.Int32 local3 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Boolean RemoveModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Int32 GetModifiableId()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> GetOrAddModificationsBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.Float3ModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.Float3ModificationBuffer>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.Float3ModificationBuffer> buffer = .GetBuffer<ProjectM.Float3ModificationBuffer>()
		endif
        
		this._BaseValue = constant13
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat3
	System.Boolean Equals(ProjectM.ModifiableFloat3 other)
		System.Single single = this._Value.z
		System.Single single2 = other._Value.z
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0

		if (local6 != 0)

		    if (local5 == 0)
		    endif
            
		endif
        
		return local4


