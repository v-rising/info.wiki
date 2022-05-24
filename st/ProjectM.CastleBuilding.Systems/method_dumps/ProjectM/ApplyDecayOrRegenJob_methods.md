Type: ApplyDecayOrRegenJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ApplyDecayOrRegenJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 96 = 96
		System.Boolean completeRemaining = this.CompleteRemaining

		if (completeRemaining == False)

		    System.Boolean boolean = .ExecuteChunk(firstEntityIndex) //(Int32 chunkIndex)

		    if (boolean == False)
                goto INSN_184BDA5CE
            endif
		    System.Boolean completeRemaining2 = this.CompleteRemaining

		    if (completeRemaining2 == False)
                goto INSN_184BD9DCC
            endif
		endif
        

		System.Boolean boolean2 = .RemainingChunk(firstEntityIndex) //(Int32 chunkIndex)

		if (boolean2 == False)
            goto INSN_184BDA5CE
        endif

		INSN_184BD9DCC:

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.CastleBuilding.CastleHeartConnection> castleHeartConnectionType = this.CastleHeartConnectionType

		Unity.Collections.NativeArray`1<ProjectM.CastleBuilding.CastleHeartConnection> nativeArray2 = .GetNativeArray<ProjectM.CastleBuilding.CastleHeartConnection>()

		if (constant18 <= 0)
            goto INSN_184BDA5C6
        endif
		ulong local17 = 0
		System.Int64 local18 = 0x38000000
		  = .

		T item = .Item
		  = .

		ProjectM.CastleDecayAndRegen item2 = .Item

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_184BD9F52
        endif

		T item3 = .Item
		  = .

		if (item3 != local17)
            goto INSN_184BDA553
        endif

		INSN_184BD9F52:

		System.Boolean boolean4 = this.HasComponent()

		if (boolean4 != False)
            goto INSN_184BDA166
        endif

		System.Single right = base.right
		Unity.Mathematics.half local27 = item2.DecayPercentageOnTick
		System.UInt16 local28 = local27.value
		Unity.Mathematics.half local30 = item2.DecayPercentageOnTick

		if (right > )
            goto INSN_184BDA549
        endif

		[instruction error - managed method being called is null]
		Unity.Mathematics.half local32 = item2.DecayPercentageOnTick
		System.UInt16 local33 = local32.value
		System.Int64 local35 = 0x38000000
		local35 += local32

		if (item2 != 0)
            goto INSN_184BDA508
        endif

		[instruction error - managed method being called is null]
		Unity.Mathematics.half local37 = item2.DecayPercentageOnTick

		if (constant21 <= right)
            goto INSN_184BDA508
        endif

		[instruction error - managed method being called is null]

		INSN_184BDA166:

		T item4 = local18.Item
		  = .
		  = .
		  = .
		  = .
		  = .

		if (local28 != constant56)
            goto INSN_184BDA54F
        endif

		System.Boolean isProcessing = local18.IsProcessing

		if (isProcessing == False)
            goto INSN_184BDA2BA
        endif
		local18 += constant51

		[instruction error - managed method being called is null]
		EntityCommandBufferSafe healthChangeCommandBuffer = this.healthChangeCommandBuffer
		ulong local45 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()

		INSN_184BDA2BA:

		[instruction error - managed method being called is null]

		if (constant55 > )
            goto INSN_184BDA549
        endif

		[instruction error - managed method being called is null]
		System.Single decayModifier = this.DecayModifier
		System.Int64 local55 = 0x38000000
		local55 += constant60
		  = decayModifier * .

		if (constant60 != 0)
            goto INSN_184BDA508
        endif

		[instruction error - managed method being called is null]

		if (decayModifier <= constant55)
            goto INSN_184BDA508
        endif

		[instruction error - managed method being called is null]

		INSN_184BDA508:

		if (decayModifier <= 1.1920928955078125E-07)
            goto INSN_184BDA549
        endif
		ulong local58 = 0

		[instruction error - managed method being called is null]
		EntityCommandBufferSafe healthChangeCommandBuffer2 = this.healthChangeCommandBuffer

		Unity.Entities.Entity entity2 = ProjectM.StatChangeEvent.CreateStatChangeEvent()

		INSN_184BDA549:

		INSN_184BDA54F:

		INSN_184BDA553:

		if (decayModifier != 1.1920928955078125E-07)
            goto INSN_184BD9ED0
        endif

		INSN_184BDA5C6:

		INSN_184BDA5CE:
		return


