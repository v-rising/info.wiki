Type: BoneFromEntityHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BoneFromEntityHelper
	static System.Void Function(Stunlock.Sequencer.Blackboard blackboard, Unity.Collections.NativeList`1<ProjectM.Hybrid.BoneRequest> boneRequests, Unity.Collections.NativeList`1<Unity.Transforms.LocalToWorld> boneResults, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> getLocalToWorld, Unity.Entities.Entity entity, Stunlock.Sequencer.HybridBoneEnum bone, System.Int32 requestParameterIndex, System.Nullable`1<System.Int32> outputPositionIndex, System.Nullable`1<System.Int32> outputRotationIndex, Stunlock.Sequencer.GraphPlaybackType playbackType)
		ulong local10 = 0

		if (get_Value != 0)

		    if (get_Value != 0)

		        if (get_Value == 1)

		            System.Boolean boolean = getLocalToWorld.HasComponent()

		            if (boolean != False)

		                System.Int32 value = getLocalToWorld.Value

		                Unity.Transforms.LocalToWorld item = getLocalToWorld.Item
		                  = item.
		                  = item.
		                  = item.

		                Unity.Mathematics.float3 position = .Position
		                System.Single single = position.z

		                blackboard.WriteRegister<Unity.Mathematics.float3>()

		                System.Int32 value2 = blackboard.Value
		                value = value2

		                T item2 = blackboard.Item
		                  = .
		                  = .
		                  = .

		                Unity.Mathematics.quaternion rotation = .Rotation

		                blackboard.WriteRegister<Unity.Mathematics.quaternion>()
		            else

		                System.Int32 int32 = blackboard.ReadRegister<System.Int32>()

		                T item3 = blackboard.Item
		                  = .
		                  = .
		                  = .

		                System.Int32 value3 = blackboard.Value

		                System.Int32 value4 = .Value
		                  = value4.

		                blackboard.WriteRegister<Unity.Mathematics.float3>()

		                System.Int32 value5 = blackboard.Value
		                value3 = value5

		                System.Int32 value6 = .Value

		                blackboard.WriteRegister<Unity.Mathematics.quaternion>()
		            else

		                System.Boolean boolean2 = getLocalToWorld.HasComponent()

		                if (boolean2 != False)

		                    System.Int32 value7 = getLocalToWorld.Value

		                    Unity.Transforms.LocalToWorld item4 = getLocalToWorld.Item
		                      = item4.
		                      = item4.
		                      = item4.

		                    Unity.Mathematics.float3 position2 = .Position
		                    System.Single single2 = position2.z

		                    blackboard.WriteRegister<Unity.Mathematics.float3>()

		                    System.Int32 value8 = blackboard.Value
		                    value7 = value8

		                    T item5 = blackboard.Item
		                      = .
		                      = .
		                      = .

		                    Unity.Mathematics.quaternion rotation2 = .Rotation

		                    blackboard.WriteRegister<Unity.Mathematics.quaternion>()
		                endif
                        

		                System.Int32 length = boneRequests.Length

		                blackboard.WriteRegister<System.Int32>()

		                boneRequests.Add()
		            endif
                    
		            return
		        endif
                
		        System.NotImplementedException notImplementedException = new System.NotImplementedException()

		        notImplementedException..ctor()


