Type: Modifications


	Generated Pseudocode:

	Declaring Type: ProjectM.Modifications
	static ProjectM.ModificationId ApplyModification(ProjectM.ModificationIDs modificationIDs, ProjectM.ModificationType modType, TModValue modValue, System.Int32 priority, System.Int32 modifiableIdentifier, Unity.Entities.DynamicBuffer`1<TMod> modifications, Unity.Entities.Entity source)
		System.Int32 local7 = modType.value__
		ulong local8 = 0

		ProjectM.ModificationId modificationId = modificationIDs.NewModificationId()
		System.Int32 local11 = modificationId.Id
		  = .

		[instruction error - managed method being called is null]

		if (-1000 > 0)
		      = .

		    [instruction error - managed method being called is null]
		      = .
		    local8 += 1

		    [instruction error - managed method being called is null]
		endif
        
		  = .
		  = .

		[instruction error - managed method being called is null]
		return local11
		  = .
		  = priority.

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.Modifications
	static System.Boolean ModifyModification(ProjectM.ModificationId id, TModValue modValue, Unity.Entities.DynamicBuffer`1<TMod> modifications)
		System.Int32 local3 = id.Id
		ulong local4 = 0

		System.Int32 length = modifications.Length

		if (length > 0)

		    [instruction error - managed method being called is null]
		      = length.

		    if ( == local3)
                goto INSN_182CFF7DA
            endif
		    local4 += 1
		      = length.

		    System.Int32 length2 = modifications.Length
		endif
        
		ulong local9 = 0
		return local9

		INSN_182CFF7DA:
		Unity.Entities.BufferHeader* local10 = modifications.m_Buffer

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.Modifications
	static System.Boolean RemoveModification(ProjectM.ModificationId id, Unity.Entities.DynamicBuffer`1<TMod> modifications)
		System.Int32 local2 = id.Id
		ulong local3 = 0

		System.Int32 length = modifications.Length

		if (length > 0)

		    [instruction error - managed method being called is null]
		      = length.

		    if ( == local2)
                goto INSN_182CFFE68
            endif
		      = local3.
		    local3 += 1

		    System.Int32 length2 = modifications.Length
		endif
        
		ulong local7 = 0
		return local7

		INSN_182CFFE68:

		[instruction error - managed method being called is null]


