Type: AggroUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Int32 Add(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer, Unity.Entities.Entity producer)
		ulong local2 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FAF139
            endif
		    local2 += 1

		    System.Int32 length2 = .Length
		endif
        

		System.Int32 int32 = .Add()

		System.Int32 length3 = .Length
		return length3

		INSN_180FAF139:



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Int32 AddAssumeNew(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer, Unity.Entities.Entity producer)
		ulong local3 = 0

		System.Int32 int32 = buffer.Add(local3) //(T elem)

		System.Int32 length = buffer.Length
		return length



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Boolean TryGetIndexOf(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer, Unity.Entities.Entity producer, System.Int32& result)
		ulong local3 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FB036C
            endif
		    local3 += 1

		    System.Int32 length2 = buffer.Length
		endif
        
		ulong local8 = 0
		return local8

		INSN_180FB036C:
		result.m_value = local3



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Boolean Contains(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer, Unity.Entities.Entity producer)
		ulong local3 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FAF840
            endif
		    local3 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local8 = 0
		return local8

		INSN_180FAF840:
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Boolean ContainsExcludeNonAggroable(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer, Unity.Entities.Entity producer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> getAggroable)
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FAF559
            endif
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local11 = 0
		return local11

		INSN_180FAF559:

		T item2 = .Item
		  = .
		  = .

		System.Boolean boolean = getAggroable.HasComponent()

		if (boolean != False)

		    T item3 = .Item

		    System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Boolean ContainsExcludeNonAggroable(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer, Unity.Entities.Entity producer, Unity.Entities.EntityManager entityManager)
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FAF6F5
            endif
		    local4 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local11 = 0
		return local11

		INSN_180FAF6F5:

		T item2 = .Item
		  = .
		  = .

		System.Boolean boolean = .HasComponent<ProjectM.Aggroable>()

		if (boolean != False)

		    ProjectM.Aggroable componentData = .GetComponentData<ProjectM.Aggroable>()

		    System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Single Accumulate(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> buffer, Unity.Entities.Entity producer, System.Single value)
		ulong local3 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FAEE4D
            endif
		    local3 += 1

		    System.Int32 length2 = buffer.Length
		endif
        

		System.Int32 int32 = buffer.Add()
		return value

		INSN_180FAEE4D:

		buffer.set_Item()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Void Set(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> buffer, Unity.Entities.Entity producer, System.Single value)
		ulong local3 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FB0124
            endif
		    local3 += 1

		    System.Int32 length2 = buffer.Length
		endif
        

		System.Int32 int32 = buffer.Add()
		return

		INSN_180FB0124:

		buffer.set_Item()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Void Add(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> buffer, Unity.Entities.Entity producer)
		ulong local3 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FAF242
            endif
		    local3 += 1

		    System.Int32 length2 = .Length
		endif
        

		System.Int32 int32 = buffer.Add()

		INSN_180FAF242:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Void AddAssumeNew(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> buffer, Unity.Entities.Entity producer)

		System.Int32 int32 = buffer.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Boolean Contains(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> buffer, Unity.Entities.Entity producer)
		ulong local2 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FAF91C
            endif
		    local2 += 1

		    System.Int32 length2 = buffer.Length
		endif
        
		ulong local7 = 0
		return local7

		INSN_180FAF91C:
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Void SetIfLower(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> buffer, Unity.Entities.Entity producer, System.Single value)
		ulong local3 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FAFE74
            endif
		    local3 += 1

		    System.Int32 length2 = buffer.Length
		endif
        

		System.Int32 int32 = buffer.Add()
		return

		INSN_180FAFE74:

		System.Single single = Unity.Mathematics.math.min()

		buffer.set_Item()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Boolean SetIfNew(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> buffer, Unity.Entities.Entity producer, System.Single value)
		ulong local4 = 0

		System.Int32 length = buffer.Length

		if (length > 0)
		    System.Int32 1 = 1

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]
		    local4 += 1

		    System.Int32 length2 = buffer.Length

		    if (1 != 0)
		    else

		        System.Int32 int32 = buffer.Add()
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Void Decay(Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> buffer, Unity.Collections.NativeList`1<Unity.Entities.Entity>& entities, System.Single value)
		ulong local3 = 0
		ulong local4 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    T item = .Item
		    ulong local7 = 0
		      = .

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        Unity.Entities.Entity item2 = .Item

		        [instruction error - managed method being called is null]

		        if (item2 != 0)
                    goto INSN_180FAFD00
                endif
		        local7 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    buffer.set_Item()

		    INSN_180FAFD00:
		    local4 += 1

		    System.Int32 length4 = buffer.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Void ClearAggro(ProjectM.AggroConsumer& aggroConsumer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> aggroBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer> alertBuffer)

		aggroBuffer.Clear()

		alertBuffer.Clear()
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		aggroConsumer. = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		aggroConsumer.AlertTarget._Entity.Version = NetworkedEntity
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Void CopyAggro(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> fromAggroBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> toAggroBuffer)
		ulong local2 = 0

		System.Int32 length = fromAggroBuffer.Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Int32 int32 = ProjectM.AggroUtility.Add()
		    local2 += 1

		    System.Int32 length2 = fromAggroBuffer.Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Void CopyAggro(Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> fromAggroBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> toAggroBuffer, Unity.Entities.Entity toEntity, ProjectM.TeamChecker& teamChecker)
		ulong local4 = 0
		System.Int64 local5 = 256
		ulong local6 = 0

		System.Int32 local7 = fromAggroBuffer.Length

		if (local7 > 0)

		    T local8 = .Item
		    System.Int64 local9 = 2
		      = .
		    System.Int32 local10 = teamChecker._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Boolean TooFarFromPreCombatPosition(ProjectM.AggroConsumer& aggroConsumer, Unity.Mathematics.float3 position)
		System.Single maxDistanceFromPreCombatPosition = aggroConsumer.MaxDistanceFromPreCombatPosition
		ulong local3 = 0

		if (maxDistanceFromPreCombatPosition <= local3)
		    ulong local4 = 0
		    return local4
		endif
        
		System.Single single = position.z
		System.Single single2 = aggroConsumer.PreCombatPosition.y
		System.Single single3 = aggroConsumer.PreCombatPosition.z
		return single3



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Boolean TryFindExternalElementIndex(Unity.Entities.DynamicBuffer`1<ProjectM.ExternalAggroBufferElement> buffer, Unity.Entities.Entity source, System.Int32& result)
		ulong local3 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_180FB0297
            endif
		    local3 += 1

		    System.Int32 length2 = buffer.Length
		endif
        
		ulong local9 = 0
		return local9

		INSN_180FB0297:
		result.m_value = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroUtility
	static System.Void CleanupExternalAggroBuffer(Unity.Entities.DynamicBuffer`1<ProjectM.ExternalAggroBufferElement> externalAggroBuffer, ProjectM.Scripting.ServerGameManager& game)

		System.Int32 length = externalAggroBuffer.Length

		T item = .Item

		if (constant11 != 0)

		    System.Boolean boolean = game.HasComponent<ProjectM.PrefabGUID>()

		    if (boolean != False)
                goto INSN_180FAF330
            endif
		endif
        

		externalAggroBuffer.RemoveAt(length) //(Int32 index)

		INSN_180FAF330:
		return


