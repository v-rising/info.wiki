Type: MoveEquipmentJob


	Generated Pseudocode:

	Declaring Type: ProjectM.ItemPositionUpdater/MoveEquipmentJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)

		    System.Boolean isCreated = .IsCreated

		    if (isCreated == False)
		        ulong local7 = 0
		        System.Int32 2 = 2

		        ..ctor(2) //(Allocator allocator)
		        this._EquipmentEntities = local7
		    endif
            

		    Unity.Collections.NativeArray`1<ProjectM.Equipment> nativeArray = .GetNativeArray<ProjectM.Equipment>()
		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()
		    ulong local13 = 0

		    System.Int32 count = chunk.Count

		    if (count <= 0)
                goto INSN_181964918
            endif

		    ProjectM.Equipment elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.Equipment>()

		    Unity.Transforms.Translation elementAsReadonlyRef2 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()

		    .Clear()
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _EquipmentEntities = this._EquipmentEntities

		    elementAsReadonlyRef.GetAllEquipmentEntities(_EquipmentEntities) //(NativeList`1 equipment)
		    ulong local21 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_1819648ED
            endif

		    Unity.Entities.Entity item = .Item

		    System.Boolean boolean2 = .HasComponent(item) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1819648D7
            endif
		      = elementAsReadonlyRef2.

		    .set_Item()

		    INSN_1819648D7:
		    local21 += 1

		    System.Int32 length2 = .Length

		    INSN_1819648ED:
		    local13 += 1

		    System.Int32 count2 = chunk.Count

		    INSN_181964918:
		endif
        
		return


