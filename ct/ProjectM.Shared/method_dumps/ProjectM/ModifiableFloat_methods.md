Type: ModifiableFloat


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Single get_Value()
		System.Single _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Void set_Value(System.Single value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Single GetBaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	static System.Single op_Implicit(ProjectM.ModifiableFloat e)
		System.Single _Value = e._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	static ProjectM.ModifiableFloat Create(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, System.Single value)

		System.Boolean boolean = .HasComponent<ProjectM.FloatModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.FloatModificationBuffer>()
		endif
        
		ulong local5 = 0

		System.UInt16 newModifiableValueId = ProjectM.SharedModifiableFunctions.GetNewModifiableValueId()
		entity. = newModifiableValueId
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	static ProjectM.ModifiableFloat ForceSet(System.Single value)
		. = 0
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Single ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.get_BaseValue()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Void ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.set_BaseValue(System.Single value)
		this._BaseValue = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Single ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.get_Value()
		System.Single _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Void ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.set_Value(System.Single value)
		this._Value = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.UInt16 ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.get_Id()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Void ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.set_Id(System.UInt16 value)
		this._Identifier = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Void ProjectM.IModifiable<System.Single,ProjectM.FloatModificationBuffer>.UpdateCalculatedValue(Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> modifications)

		Unity.Entities.DynamicBuffer`1<ProjectM.ModificationData`1<System.Single>> dynamicBuffer = .Reinterpret<ProjectM.ModificationData`1<System.Single>>()
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    System.UInt16 _Identifier = this._Identifier

		    if ( == _Identifier)

		        if (constant16 <= 6)
		            _Identifier += constant14
		              = .

		            System.Single single = Unity.Mathematics.math.min()
		              = .

		            System.Single single2 = Unity.Mathematics.math.max()
		            single = single2
		              = single * .
		              = .
		        else

		            System.String string = System.String.Format()

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endif
                
		        local4 += 1

		        System.Int32 length2 = string.Length
		    endif
            
		    this._Value = constant10
		    return
		    local4 += length
		    local4 += local4
		    length += get_Length
		     += "ModifiableFloat - ModificationType {0} not implemented!"



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	ProjectM.ModificationId ApplyModification(ProjectM.ModificationStructure modificationStructure, ProjectM.ModificationType modType, System.Single modValue, System.Int32 priority, Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> modifications, Unity.Entities.Entity self, Unity.Entities.Entity target)
		System.Int32 local8 = modType.value__
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStructure.ModificationReferences

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Boolean ModifyModification(ProjectM.ModificationId id, System.Single modValue, Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> modifications)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, System.Single modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Boolean ModifyModification(ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, System.Single modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	ProjectM.ModificationId ApplyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity other, ProjectM.ModificationType modType, System.Single modValue, System.Int32 priority)

		ProjectM.ModificationId modificationId = ProjectM.ModifiableFunctions`3.ApplyModification()
		return modificationId



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Boolean ModifyModification(ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, System.Single modValue)
		System.Int32 local5 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.ModifyModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Void Set(System.Single newValue, Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> modifications)

		ProjectM.ModifiableFunctions`3.Set()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Boolean RemoveModification(ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> modifications)
		System.Int32 local3 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Boolean RemoveModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		System.Boolean boolean = ProjectM.ModifiableFunctions`3.RemoveModification()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Int32 GetModifiableId()
		System.UInt16 _Identifier = this._Identifier
		return _Identifier



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> GetOrAddModificationsBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.FloatModificationBuffer>()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.FloatModificationBuffer>()
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.FloatModificationBuffer> buffer = .GetBuffer<ProjectM.FloatModificationBuffer>()
		endif
        
		this._BaseValue = constant13
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFloat
	System.Boolean Equals(ProjectM.ModifiableFloat other)
		return True
		ulong local3 = 0
		return local3


