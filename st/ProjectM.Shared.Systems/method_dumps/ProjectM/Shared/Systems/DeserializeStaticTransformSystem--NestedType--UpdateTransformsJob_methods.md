Type: UpdateTransformsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DeserializeStaticTransformSystem/UpdateTransformsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Rotation> rotationType = this.RotationType

		Unity.Collections.NativeArray`1<Unity.Transforms.Rotation> nativeArray3 = .GetNativeArray<Unity.Transforms.Rotation>()
		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> localToWorldType = this.LocalToWorldType

		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> nativeArray4 = .GetNativeArray<Unity.Transforms.LocalToWorld>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.StaticTransformCompatible> staticTransformCompatibleType = this.StaticTransformCompatibleType

		Unity.Collections.NativeArray`1<ProjectM.StaticTransformCompatible> nativeArray5 = .GetNativeArray<ProjectM.StaticTransformCompatible>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.DisabledWaitingForTransform> disabledWaitingForTransformType = this.DisabledWaitingForTransformType

		System.Boolean boolean = chunk.Has<ProjectM.DisabledWaitingForTransform>(disabledWaitingForTransformType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.DisabledDueToNoPlayersInRange> disabledDueToNoPlayersInRangeType = this.DisabledDueToNoPlayersInRangeType

		System.Boolean boolean2 = chunk.Has<ProjectM.DisabledDueToNoPlayersInRange>(disabledDueToNoPlayersInRangeType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		System.Int32 count = chunk.Count

		if (count > 0)
		    ulong local23 = 0

		    if ( == local23)

		        System.Boolean boolean3 = chunk.Has<ProjectM.DisabledDueToNoPlayersInRange>()
		          = boolean3.

		        System.Single eulerRotationFromTileRotation = ProjectM.Tiles.TileUtility.GetEulerRotationFromTileRotation()
		    else

		        System.Boolean boolean4 = .TryFindTransform()

		        if (boolean4 == False)
                    goto INSN_180FAB4CA
                endif

		        Unity.Mathematics.float3 position = MathExtensions.GetPosition()

		        Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()

		        System.Boolean boolean5 = .HasComponent()

		        if (boolean5 != False)

		            Unity.Mathematics.float3 scale = MathExtensions.GetScale()

		            .set_Item()
		        endif
                

		        this.RemoveComponent<ProjectM.DisabledWaitingForTransform>()

		        if ( != 0)
                    goto INSN_180FAB4EE
                endif

		        this.RemoveComponent<Unity.Entities.Disabled>()

		        INSN_180FAB4CA:

		        this.AddComponent<ProjectM.DisabledWaitingForTransform>()

		        this.AddComponent<Unity.Entities.Disabled>()

		        INSN_180FAB4EE:

		        .set_Item()
		        local21 += 1
		         += 8
		         += 36
		          = local43.
		         += 12
		          = local43.
		         += 16
		          = local43.
		         += 64

		        System.Int32 count2 = .Count
		    endif
            
		    return


