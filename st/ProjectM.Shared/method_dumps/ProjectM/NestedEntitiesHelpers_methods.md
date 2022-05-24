Type: NestedEntitiesHelpers


	Generated Pseudocode:

	Declaring Type: ProjectM.NestedEntitiesHelpers
	static System.Void TryGetNestedEntitiesWith(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity parentEntity, Unity.Collections.NativeList`1<Unity.Entities.Entity> result)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<Unity.Entities.LinkedEntityGroup>()

		if (boolean != False)

		    result.Add()
		endif
        

		System.Boolean boolean2 = .HasComponent<Unity.Entities.LinkedEntityGroup>()

		if (boolean2 == False)
            goto INSN_1828FA8FE
        endif

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()
		ulong local7 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1828FA8F9
        endif

		Unity.Entities.LinkedEntityGroup item = .Item

		[instruction error - managed method being called is null]

		if (item != 0)
            goto INSN_1828FA8DD
        endif
		  = item.

		INSN_1828FA8DD:
		local7 += 1

		System.Int32 length2 = .Length

		INSN_1828FA8F9:

		INSN_1828FA8FE:
		return


