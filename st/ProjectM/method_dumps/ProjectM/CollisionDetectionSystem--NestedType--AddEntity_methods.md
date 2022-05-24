Type: AddEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetectionSystem/AddEntity
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local5 = 0

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.CollisionRadius> collisionRadiusType = this.CollisionRadiusType

		Unity.Collections.NativeArray`1<ProjectM.CollisionRadius> nativeArray3 = .GetNativeArray<ProjectM.CollisionRadius>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.CollisionRadius> collisionRadiusType2 = this.CollisionRadiusType

		System.Boolean boolean = chunk.Has<ProjectM.CollisionRadius>(collisionRadiusType2) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Team> teamType = this.TeamType

		Unity.Collections.NativeArray`1<ProjectM.Team> nativeArray4 = .GetNativeArray<ProjectM.Team>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Team> teamType2 = this.TeamType

		System.Boolean boolean2 = chunk.Has<ProjectM.Team>(teamType2) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.FactionReference> factionReferenceType = this.FactionReferenceType

		Unity.Collections.NativeArray`1<ProjectM.FactionReference> nativeArray5 = chunk.GetNativeArray<ProjectM.FactionReference>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.FactionReference> factionReferenceType2 = this.FactionReferenceType

		System.Boolean boolean3 = chunk.Has<ProjectM.FactionReference>(factionReferenceType2) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Aggroable> aggroableType = this.AggroableType

		Unity.Collections.NativeArray`1<ProjectM.Aggroable> nativeArray6 = .GetNativeArray<ProjectM.Aggroable>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Aggroable> aggroableType2 = this.AggroableType

		System.Boolean boolean4 = chunk.Has<ProjectM.Aggroable>(aggroableType2) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Dead> deadType = this.DeadType

		System.Boolean boolean5 = chunk.Has<ProjectM.Dead>(deadType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.AiPointOfInterest> aiPointOfInterestType = this.AiPointOfInterestType

		System.Boolean boolean6 = chunk.Has<ProjectM.AiPointOfInterest>(aiPointOfInterestType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		if (boolean6 > False)
		     -= chunk
		    local16 -= local25

		    if ( != 0)
		    else
		    endif
            

		    if ( == 0)
                goto INSN_1846F4CB0
            endif

		    INSN_1846F4CB0:

		    if ( == 0)
                goto INSN_1846F4CE3
            endif

		    INSN_1846F4CE3:
		    ulong local34 = 0

		    if ( == 0)
                goto INSN_1846F4D14
            endif

		    System.Boolean boolean7 = ProjectM.ModifiableBool.op_Implicit()

		    INSN_1846F4D14:

		    Unity.Mathematics.int2 int2 = ProjectM.CollisionDetection.ToCell()

		    .Add()
		     += 8
		     += 4

		    if ( == 0)
		    endwhile
            
		    goto INSN_1846F4C89
            
		endif
        
		return


