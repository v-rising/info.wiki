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
                    goto INSN_1837B924E
                endif

		        System.Boolean boolean2 = .TryGetNextValue()

		        if (boolean2 == False)
		        endif
                

		        .Add()
		    endif
            
		    Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStructure.ModificationReferences
		      = .

		    if ( != 1)
                goto INSN_1837B929A
            endif

		    INSN_1837B929A:

		    if ( != 1)
                goto INSN_1837B92AB
            endif

		    INSN_1837B92AB:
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
            goto INSN_1837BA282
        endif

		if ( != 1)
            goto INSN_1837BA1B9
        endif

		INSN_1837BA1B9:
		  = boolean.

		[instruction error - managed method being called is null]
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modStructure.ModificationReferences

		if ( != 1)
            goto INSN_1837BA211
        endif

		INSN_1837BA211:

		if ( != 1)
            goto INSN_1837BA222
        endif

		INSN_1837BA222:
		  = modStructure.
		  = boolean.
		  = modStructure.
		  = boolean.

		INSN_1837BA282:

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
            goto INSN_1837B811C
        endif

		INSN_1837B811C:
		return constant10



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static ProjectM.ModificationId ApplyModification(TModifiable& modifiable, ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.ModificationType modType, TValue modValue, System.Int32 priority)
		ProjectM.ModificationIDs _ModificationIDs = game._ModificationIDs

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1837B843C
        endif

		INSN_1837B843C:
		return constant10



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean ModifyModification(TModifiable& modification, ProjectM.ModificationId id, TValue modValue, Unity.Entities.DynamicBuffer`1<TModification> modifications, System.Boolean log)
		System.Int32 local5 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1837BB144
        endif

		INSN_1837BB144:
		  = modifications.

		if ("Tried to remove modification but the modifications buffer didn't have a modification with ID :{0}." == 0)
            goto INSN_1837BB189
        endif

		modification.ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.UpdateCalculatedValue()

		INSN_1837BB189:

		if ( == 0)
            goto INSN_1837BB1E5
        endif

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_1837BB1E5:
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
            goto INSN_1837BA928
        endif

		if ( != 1)
            goto INSN_1837BA80B
        endif

		INSN_1837BA80B:
		  = boolean.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_1837BA84D
        endif

		INSN_1837BA84D:

		if ( != 1)
            goto INSN_1837BA85E
        endif

		INSN_1837BA85E:
		  = boolean.
		  = boolean.

		if (boolean != False)
            goto INSN_1837BA919
        endif

		System.String string = System.String.Format("Tried to modify modification on entity: {0} but the modifications buffer didn't have a modification with ID :{1}.", boolean, boolean) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_1837BA919:
		return boolean

		INSN_1837BA928:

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
            goto INSN_1837BA6ED
        endif

		INSN_1837BA6ED:

		[instruction error - managed method being called is null]
		return constant4



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean ModifyModification(TModifiable& modification, ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id, TValue modValue)
		System.Int32 local5 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1837BC49D
        endif

		INSN_1837BC49D:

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
            goto INSN_1837BD582
        endif

		if ( != 1)
            goto INSN_1837BD441
        endif

		INSN_1837BD441:
		  = boolean.

		[instruction error - managed method being called is null]

		if ( != 1)
            goto INSN_1837BD486
        endif

		INSN_1837BD486:

		if ( != 1)
            goto INSN_1837BD497
        endif

		INSN_1837BD497:
		  = boolean.
		  = boolean.

		if (boolean != False)
            goto INSN_1837BD573
        endif

		System.String string = System.String.Format("Tried to remove modification on entity: {0}:{1} but the modifications buffer didn't have a modification with ID :{2}.", boolean, boolean, boolean) //(String format, Object arg0, Object arg1, Object arg2)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_1837BD573:
		return boolean

		INSN_1837BD582:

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
            goto INSN_1837BC75D
        endif

		INSN_1837BC75D:

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean RemoveModification(TModifiable& modification, ProjectM.Scripting.ClientGameManager game, Unity.Entities.Entity entity, ProjectM.ModificationId id)
		System.Int32 local4 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1837BC6AD
        endif

		INSN_1837BC6AD:

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Boolean RemoveModification(TModifiable& modification, ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<TModification> modifications, System.Boolean log)
		System.Int32 local4 = id.Id

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_1837BC844
        endif

		INSN_1837BC844:
		  = modifications.

		if ("Tried to remove modification but the modifications buffer didn't have a modification with ID :{0}." == 0)
            goto INSN_1837BC885
        endif

		modification.ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.UpdateCalculatedValue()

		INSN_1837BC885:

		if (log == False)
            goto INSN_1837BC8DC
        endif

		System.String string = System.String.Format()

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_1837BC8DC:
		ulong local11 = 0
		return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.ModifiableFunctions`3
	static System.Void Set(TModifiable& modification, TValue newValue, Unity.Entities.DynamicBuffer`1<TModification> modifications)
		modification. = newValue

		modification.ProjectM.IModifiable<System.Boolean,ProjectM.BoolModificationBuffer>.UpdateCalculatedValue()
		return


