Type: AddEntitiesToUsersJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/AddEntitiesToUsersJob
	System.Void Execute()
		System.Int32 m_Length = this.UserEntityFromUserIndex.m_Length
		ulong local2 = 0
		System.Int64 local3 = 0xFFFFFFFFFFFFFF0

		if (local2 <= m_Length)
		endif
        

		if (local2 > m_Length)
            goto INSN_1846CAB5C
        endif

		INSN_1846CAB5C:

		if (local3 > m_Length)
            goto INSN_1846CAB8A
        endif

		INSN_1846CAB8A:
		ulong local7 = 0

		if (m_Length <= 0)
            goto INSN_1846CAC66
        endif
		ulong local8 = 0
		 -= constant22
		 -= constant22
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntityFromUserIndex = this.UserEntityFromUserIndex

		[instruction error - managed method being called is null]

		if (local3 != 0)
            goto INSN_1846CAC4B
        endif

		Unity.Entities.DynamicBuffer`1<Unity.Entities.Entity> item = userEntityFromUserIndex.Item

		Unity.Entities.DynamicBuffer`1<Unity.Entities.Entity> item2 = userEntityFromUserIndex.Item

		Unity.Entities.DynamicBuffer`1<Unity.Entities.Entity> item3 = userEntityFromUserIndex.Item

		INSN_1846CAC4B:
		local7 += 1
		local8 += 8
		 += 16

		INSN_1846CAC66:
		System.Int64 local15 = 0xFFFFFFFF
		ulong local16 = 0

		System.Int32 length = this.Length

		if (length <= 0)
            goto INSN_1846CB20A
        endif

		T item4 = this.Item

		if (this == local15)
            goto INSN_1846CAED5
        endif
		item4 += item4

		System.Boolean isCreated = this.IsCreated

		if (isCreated != False)
            goto INSN_1846CAED5
        endif

		if ( <= item4)
            goto INSN_1846CAD2D
        endif

		INSN_1846CAD2D:
		System.Int64 local22 = 5
		System.Object[] local23 = new System.Object[5]
		local23[0] = local24
		local23[1] = local25
		local23[2] = local26
		local23[3] = local27
		local23[4] = local28

		System.String string = System.String.Format("Invalid PrioritizationData. UserIndex: {0}, NetworkId: {1}:{2}, UserEntity: {3}:{4}.", local23) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		System.Int64 local32 = 0xFFFFFFFF

		INSN_1846CAED5:

		System.Int32 length2 = string.Length

		if (length2 <= constant22)
            goto INSN_1846CAFFA
        endif

		T item5 = string.Item
		ulong local35 = 0

		if (local35 == 0)
            goto INSN_1846CB1E7
        endif

		System.Int32 int32 = string.Add()

		System.Single panic = ProjectM.Network.PrioritizeSystem/AddEntitiesToUsersJob.GetPanic()

		System.Int32 int322 = string.Add()

		INSN_1846CAFFA:

		if ( <= local32)
            goto INSN_1846CB00D
        endif

		INSN_1846CB00D:
		System.Int64 local42 = 6
		System.Object[] local43 = new System.Object[6]

		System.Int32 length3 = .Length
		local43[0] = length3
		local43[1] = length3
		local43[2] = length3
		local43[3] = length3
		local43[4] = length3
		local43[5] = length3

		System.String string2 = System.String.Format("Invalid PrioritizationData. userNetworkEntityState.Length: {0} UserIndex: {1}, NetworkId: {2}:{3}, UserEntity: {4}:{5}.", local43) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_1846CB1E7:
		local16 += 1

		System.Int32 length4 = this.Length

		INSN_1846CB20A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.PrioritizeSystem/AddEntitiesToUsersJob
	static System.Single GetPanic(System.Double time, System.Double nextSendTime)
		System.Single local3 = time / 3
		return local3
		ulong local4 = 0
		return local4


