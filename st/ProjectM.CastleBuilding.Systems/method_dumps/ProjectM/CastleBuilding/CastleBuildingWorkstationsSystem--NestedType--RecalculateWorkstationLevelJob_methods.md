Type: RecalculateWorkstationLevelJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/RecalculateWorkstationLevelJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.CastleWorkstation> castleWorkstationType = this.CastleWorkstationType

		Unity.Collections.NativeArray`1<ProjectM.CastleWorkstation> nativeArray2 = .GetNativeArray<ProjectM.CastleWorkstation>()
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .

		    this.RecalculateWorkstationLevel()
		    local10 += 1
		    local11. = count

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.CastleBuildingWorkstationsSystem/RecalculateWorkstationLevelJob
	System.Void RecalculateWorkstationLevel(Unity.Entities.Entity workstationEntity, ProjectM.CastleWorkstation& castleWorkstation)
		ulong local3 = 0
		ulong local4 = 0

		.RemoveComponent<ProjectM.Shared.CastleWorkstationRecalculateLevel>(workstationEntity) //(Entity e)

		T item = .Item
		ulong local6 = 0
		  = .

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item == 0)

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            ProjectM.CastleBuilding.CastleRoom item2 = .Item

		            System.Boolean isEnclosedRoom = .IsEnclosedRoom

		            if (isEnclosedRoom == False)
		            else
		            endif
                    
		            ProjectM.WorkstationLevel workstationLevel = castleWorkstation.WorkstationLevel

		            if (workstationLevel == constant36)
                        goto INSN_184961289
                    endif

		            Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		            System.Int32 length = .Length

		            if (length <= 0)
                        goto INSN_184961289
                    endif

		            T item4 = .Item
		              = .

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 == False)
                        goto INSN_184961216
                    endif

		            T item5 = .Item

		            if (constant53 == constant54)
                        goto INSN_184961269
                    endif
		            ulong local21 = 0

		            INSN_184961216:

		            System.String string = System.String.Format()

		            UnityEngine.Debug.LogError(string) //(Object message)

		            INSN_184961269:
		            local4 += 1

		            System.Int32 length2 = .Length

		            INSN_184961289:

		            System.Boolean boolean4 = .HasComponent(workstationEntity) //(Entity entity)

		            if (boolean4 == False)
                        goto INSN_1849612C5
                    endif

		            ProjectM.StationServants item6 = .Item

		            INSN_1849612C5:
		            ProjectM.WorkstationLevel workstationLevel2 = castleWorkstation.WorkstationLevel

		            if (1 != 0)
                        goto INSN_1849612D2
                    endif

		            INSN_1849612D2:

		            if (local21 != 0)
                        goto INSN_1849612FE
                    endif
		            castleWorkstation.WorkstationLevel = workstationLevel2
		            return

		            INSN_1849612FE:
		        endif
                

		        System.String string2 = System.String.Format()

		        UnityEngine.Debug.LogError(string2) //(Object message)
		    endif
            
		    castleWorkstation.WorkstationLevel = local4
		    return


