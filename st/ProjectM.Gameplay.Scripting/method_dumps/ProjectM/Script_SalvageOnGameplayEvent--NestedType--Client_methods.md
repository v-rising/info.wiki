Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Script_SalvageOnGameplayEvent/Client
	static System.Void Spawn(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local3 = 0

		ProjectM.Script_SalvageOnGameplayEventData component = .GetComponent<ProjectM.Script_SalvageOnGameplayEventData>()
		ProjectM.SequenceGUID screenshakeSequence = component.ScreenshakeSequence

		System.Boolean boolean = game.TryGetBuffer<ProjectM.HitColliderCast>()

		if (boolean != False)

		    System.Int32 length = game.Length

		    if (length > 0)
		        ulong local8 = 0

		        UnityEngine.Debug.LogError("hit collider!") //(Object message)

		        T item = .Item
		          = .
		          = .
		          = .

		        Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		          = component2.

		        Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()

		        [instruction error - managed method being called is null]
		        ulong local14 = 0
		          = component3.

		        if (component3 != 1)

		            if (component3 != 2)

		                if (component3 != 0)

		                    if (component3 == 3)

		                        Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInDonut = ProjectM.Scripting.Game/Physics.GetEntitiesInDonut()
		                    else

		                        Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInCone = ProjectM.Scripting.Game/Physics.GetEntitiesInCone()
		                    else

		                        Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()
		                    else

		                        Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBox = ProjectM.Scripting.Game/Physics.GetEntitiesInBox()
		                    endif
                            
		                endif
                        

		                Unity.Entities.Entity owner = game.GetOwner()

		                if (local14 <= 0)
                            goto INSN_181CDFCF5
                        endif
		                  = local14.

		                ProjectM.RagdollPhysicsColliderState component4 = game.GetComponent<Unity.Transforms.Rotation>(local14) //(Entity entity)

		                if (component4 == 0)
                            goto INSN_181CDFBB1
                        endif

		                Unity.Entities.Entity owner2 = game.GetOwner(local14) //(Entity entity)

		                ProjectM.RagdollDriver component5 = .GetComponent<ProjectM.RagdollDriver>()

		                INSN_181CDFBB1:

		                ProjectM.Dead component6 = game.GetComponent<ProjectM.RagdollDriver>(local14) //(Entity entity)

		                if (component6 == 0)
                            goto INSN_181CDFC13
                        endif

		                System.Boolean isAllies = game.IsAllies()

		                if (isAllies != False)
                            goto INSN_181CDFC13
                        endif

		                System.Boolean boolean2 = game.TryGetBuffer<ProjectM.HitColliderCast>(local14, local14) //(Entity entity, DynamicBuffer`1& output)

		                if (boolean2 != False)
                            goto INSN_181CDFC2C
                        endif

		                INSN_181CDFC13:
		                local3 += 1
		                local14 += 20

		                INSN_181CDFC2C:

		                Unity.Transforms.Translation component7 = game.GetComponent<Unity.Transforms.Translation>()
		                ulong local52 = 0
		                  = component7.

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (component7 == 0)
                            goto INSN_181CDFCA3
                        endif

		                Unity.Transforms.Translation component8 = .GetComponent<Unity.Transforms.Translation>()
		                System.Int32 local56 = screenshakeSequence.GuidHash
		                  = component8.

		                ProjectM.SequenceState sequenceState = game.PlaySequenceOneShot()

		                INSN_181CDFCA3:
		                Unity.Entities.EntityManager _EntityManager = game._EntityManager

		                Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClientSalvageEvent>()

		                INSN_181CDFCF5:
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_SalvageOnGameplayEvent/Client
	static System.Boolean IsAllies(ProjectM.Scripting.ClientGameManager& game, Unity.Entities.Entity entity0, Unity.Entities.Entity entity1)
		ProjectM.TeamCheckerMain _TeamChecker = game._TeamChecker
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = game._TeamChecker._TeamsChecked

		System.Boolean isAllies = .IsAllies(entity0, entity1) //(Entity selfEntity, Entity targetEntity)
		return isAllies



	Generated Pseudocode:

	Declaring Type: ProjectM.Script_SalvageOnGameplayEvent/Client
	System.Void .ctor()

		base..ctor()
		return


