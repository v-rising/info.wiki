Type: ModifiableFunctions`3


	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static ProjectM.ModificationId ApplyModification(TModifiable& modifiable, ProjectM.ModificationStructure modificationStructure, ProjectM.ModificationType modType, TValue modValue, System.Int32 priority, Unity.Entities.DynamicBuffer`1<TModification> modifications, Unity.Entities.Entity self, Unity.Entities.Entity target)
		ulong local8 = 0
		ulong local10 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local8 != 0)

		    System.Boolean boolean = .TryGetFirstValue()

		    if (boolean != False)

		        [instruction error - managed method being called is null]

		        if (boolean != False)
                    goto INSN_184D5A39E
                endif

		        System.Boolean boolean2 = .TryGetNextValue()

		        if (boolean2 == False)
		        endif
                

		        .Add()
		    endif
            
		    Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStructure.ModificationReferences
		      = .

		    if ( != 1)
                goto INSN_184D5A3EA
            endif

		    INSN_184D5A3EA:

		    if ( != 1)
                goto INSN_184D5A3FB
            endif

		    INSN_184D5A3FB:
		      = local8.
		      = local8.

		    modifiable.ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.UpdateCalculatedValue()
		    return constant29



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static ProjectM.ModificationId ApplyModification(TModifiable& modifiable, Unity.Entities.EntityManager entityManager, ProjectM.ModificationStructure modStructure, Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.ModificationType modType, TValue modValue, System.Int32 priority)

		if ( == 1)
		endif
        

		System.Boolean boolean = .HasComponent()

		if (boolean == False)
            goto INSN_184D5B3D2
        endif

		if ( != 1)
            goto INSN_184D5B309
        endif

		INSN_184D5B309:
		  = boolean.

		[instruction error - managed method being called is null]
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modStructure.ModificationReferences

		if ( != 1)
            goto INSN_184D5B361
        endif

		INSN_184D5B361:

		if ( != 1)
            goto INSN_184D5B372
        endif

		INSN_184D5B372:
		  = modStructure.
		  = boolean.
		  = modStructure.
		  = boolean.

		INSN_184D5B3D2:

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)
		ulong local19 = 0

		[instruction error - managed method being called is null]
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static ProjectM.ModificationId ApplyModification(TModifiable& modifiable, ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.ModificationType modType, TValue modValue, System.Int32 priority)
		ProjectM.ModificationIDs _ModificationIDs = game._ModificationIDs

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184D5926C
        endif

		INSN_184D5926C:
		return constant10



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static ProjectM.ModificationId ApplyModification(TModifiable& modifiable, ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.ModificationType modType, TValue modValue, System.Int32 priority)
		ProjectM.ModificationIDs _ModificationIDs = game._ModificationIDs

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184D5958C
        endif

		INSN_184D5958C:
		return constant10



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean ModifyModification(TModifiable& modification, ProjectM.ModificationId id, TValue modValue, Unity.Entities.DynamicBuffer`1<TModification> modifications, System.Boolean log)
		System.Int32 local5 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184D5C294
        endif

		INSN_184D5C294:
		  = modifications.

		if ("Tried to remove modification but the modifications buffer didn't have a modification with ID :{0}." == 0)
            goto INSN_184D5C2D9
        endif

		modification.ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.UpdateCalculatedValue()

		INSN_184D5C2D9:

		if ( == 0)
            goto INSN_184D5C335
        endif

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_184D5C335:
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean ModifyModification(TModifiable& modification, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ModificationId id, TValue modValue)
		System.Int32 local5 = id.Id

		if ( == 1)
		endif
        

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_184D5BA78
        endif

		if ( != 1)
            goto INSN_184D5B95B
        endif

		INSN_184D5B95B:
		  = boolean.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_184D5B99D
        endif

		INSN_184D5B99D:

		if ( != 1)
            goto INSN_184D5B9AE
        endif

		INSN_184D5B9AE:
		  = boolean.
		  = boolean.

		if (boolean != False)
            goto INSN_184D5BA69
        endif

		System.String string = System.String.Format("Tried to modify modification on entity: {0} but the modifications buffer didn't have a modification with ID :{1}.", boolean, boolean) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_184D5BA69:
		return boolean

		INSN_184D5BA78:

		System.String string2 = System.String.Format("Tried to modify modification on entity: {0} but that entity didn't have a {1} component.", boolean, "TModification") //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string2) //(Object message)
		ulong local16 = 0
		return local16



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean ModifyModification(TModifiable& modification, ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, TValue modValue)
		System.Int32 local5 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184D5B83D
        endif

		INSN_184D5B83D:

		[instruction error - managed method being called is null]
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean ModifyModification(TModifiable& modification, ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, TValue modValue)
		System.Int32 local5 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184D5D5ED
        endif

		INSN_184D5D5ED:

		[instruction error - managed method being called is null]
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean RemoveModification(TModifiable& modification, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		if ( == 1)
		endif
        

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)
            goto INSN_184D5E6D2
        endif

		if ( != 1)
            goto INSN_184D5E591
        endif

		INSN_184D5E591:
		  = boolean.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_184D5E5D6
        endif

		INSN_184D5E5D6:

		if ( != 1)
            goto INSN_184D5E5E7
        endif

		INSN_184D5E5E7:
		  = boolean.
		  = boolean.

		if (boolean != False)
            goto INSN_184D5E6C3
        endif

		System.String string = System.String.Format("Tried to remove modification on entity: {0}:{1} but the modifications buffer didn't have a modification with ID :{2}.", boolean, boolean, boolean) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_184D5E6C3:
		return boolean

		INSN_184D5E6D2:

		System.String string2 = System.String.Format("Tried to remove modification on entity: {0}:{1} but that entity didn't have a {2} component.", boolean, boolean, "TModification") //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.LogError(string2) //(Object message)
		ulong local15 = 0
		return local15



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean RemoveModification(TModifiable& modification, ProjectM.Scripting.ServerGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184D5D8AD
        endif

		INSN_184D5D8AD:

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean RemoveModification(TModifiable& modification, ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184D5D7FD
        endif

		INSN_184D5D7FD:

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean RemoveModification(TModifiable& modification, ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<TModification> modifications, System.Boolean log)
		System.Int32 local4 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_184D5D994
        endif

		INSN_184D5D994:
		  = modifications.

		if ("Tried to remove modification but the modifications buffer didn't have a modification with ID :{0}." == 0)
            goto INSN_184D5D9D5
        endif

		modification.ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.UpdateCalculatedValue()

		INSN_184D5D9D5:

		if (log == False)
            goto INSN_184D5DA2C
        endif

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_184D5DA2C:
		ulong local11 = 0
		return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Void Set(TModifiable& modification, TValue newValue, Unity.Entities.DynamicBuffer`1<TModification> modifications)
		modification. = newValue

		modification.ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.UpdateCalculatedValue()
		return


