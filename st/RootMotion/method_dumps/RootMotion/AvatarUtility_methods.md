Type: AvatarUtility


	Generated Pseudocode:

	Declaring Type: RootMotion.AvatarUtility
	static UnityEngine.Quaternion GetPostRotation(UnityEngine.Avatar avatar, UnityEngine.AvatarIKGoal avatarIKGoal)

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo != 0)

		        if (il2cppMethodInfo != 0)

		            if (il2cppMethodInfo == 1)
		            else
		            else
		            else
		                System.Int64 local4 = 5
		            endif
                    

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Avatar' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		            System.Int32 36 = 36

		            System.Reflection.MethodInfo method = typeFromHandle.GetMethod("GetPostRotation", 36) //(String name, BindingFlags bindingAttr)
		            ulong local10 = 0

		            System.Boolean boolean = System.Reflection.MethodInfo.op_Equality(method, local10) //(MethodInfo left, MethodInfo right)

		            if (boolean != False)
                        goto INSN_183A3A7A2
                    endif
		            System.Int64 local12 = 1
		            System.Object[] local13 = new System.Object[1]

		            if (local14 == 0)
                        goto INSN_183A3A6AB
                    endif

		            if (local14 == 0)
                        goto INSN_183A3A773
                    endif

		            INSN_183A3A6AB:
		            local13[0] = local14

		            System.Object object = method.Invoke(avatarIKGoal, local13) //(Object obj, Object[] parameters)
		            local17 = object
		            avatar. = local17
		            return avatar
		            throw new System.NullReferenceException()
		        endif
                
		        System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		        invalidOperationException..ctor("Invalid human id.") //(String message)

		        INSN_183A3A7A2:
		        System.InvalidOperationException invalidOperationException2 = new System.InvalidOperationException()

		        invalidOperationException2..ctor("Cannot find GetPostRotation method.") //(String message)



	Generated Pseudocode:

	Declaring Type: RootMotion.AvatarUtility
	static RootMotion.TQ GetIKGoalTQ(UnityEngine.Avatar avatar, System.Single humanScale, UnityEngine.AvatarIKGoal avatarIKGoal, RootMotion.TQ bodyPositionRotation, RootMotion.TQ boneTQ)
		System.Int32 local5 = avatarIKGoal.value__
		ulong local6 = 0

		if (local5 != 0)

		    if (local5 != 0)

		        if (local5 != 0)

		            if (local5 == 1)
		                System.Int32 18 = 18
		            else
		            else
		            else
		            endif
                    

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Avatar' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		            System.Int32 36 = 36

		            System.Reflection.MethodInfo method = typeFromHandle.GetMethod("GetAxisLength", 36) //(String name, BindingFlags bindingAttr)
		            ulong local15 = 0

		            System.Boolean boolean = System.Reflection.MethodInfo.op_Equality(method, local15) //(MethodInfo left, MethodInfo right)

		            if (boolean != False)
                        goto INSN_183A3A4F9
                    endif

		            System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Avatar' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		            System.Int32 36 = 36

		            System.Reflection.MethodInfo method2 = typeFromHandle2.GetMethod("GetPostRotation", 36) //(String name, BindingFlags bindingAttr)
		            ulong local22 = 0

		            System.Boolean boolean2 = System.Reflection.MethodInfo.op_Equality(method2, local22) //(MethodInfo left, MethodInfo right)

		            if (boolean2 != False)
                        goto INSN_183A3A4B0
                    endif
		            System.Int64 local24 = 1
		            System.Object[] local25 = new System.Object[1]

		            if (local26 == 0)
                        goto INSN_183A39FD1
                    endif

		            if (local26 == 0)
                        goto INSN_183A3A452
                    endif

		            INSN_183A39FD1:
		            local25[0] = local26

		            System.Object object = method2.Invoke(local26, local25) //(Object obj, Object[] parameters)
		              = object.
		              = object.
		            local30 = object

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		            RootMotion.TQ tQ = new RootMotion.TQ()

		            tQ..ctor()

		            if (local5 == 0)
                        goto INSN_183A3A0A7
                    endif

		            if (local5 != 1)
                        goto INSN_183A3A1F2
                    endif

		            INSN_183A3A0A7:
		            System.Int64 local34 = 1
		            System.Object[] local35 = new System.Object[1]

		            if (local36 == 0)
                        goto INSN_183A3A0F7
                    endif

		            if (local36 == 0)
                        goto INSN_183A3A472
                    endif

		            INSN_183A3A0F7:
		            local35[0] = local36

		            System.Object object2 = method.Invoke(local36, local35) //(Object obj, Object[] parameters)
		            local39 = object2

		            UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		            System.Single single = vector3.z
		            tQ.t.z = single

		            INSN_183A3A1F2:

		            UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse()
		            System.Single single2 = tQ.t.z

		            UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		            System.Single single3 = vector32.z
		            tQ.t.z = single3

		            UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		            tQ.q = constant72
		            System.Single single4 = tQ.t.z
		            tQ.t.z = single4

		            UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		            UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()

		            UnityEngine.Vector3 up = UnityEngine.Vector3.up

		            UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()

		            UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.LookRotation()
		            tQ.q = constant76
		            return tQ
		            throw new System.NullReferenceException()
		        endif
                
		        System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		        invalidOperationException..ctor("Invalid human id.") //(String message)

		        INSN_183A3A452:

		        INSN_183A3A472:



	Generated Pseudocode:

	Declaring Type: RootMotion.AvatarUtility
	static UnityEngine.HumanBodyBones HumanIDFromAvatarIKGoal(UnityEngine.AvatarIKGoal avatarIKGoal)

		if (avatarIKGoal != 0)

		    if (avatarIKGoal != 0)

		        if (avatarIKGoal != 0)

		            if (avatarIKGoal == 1)
		                return 
		            endif
                    
		            System.Int64 local1 = 55
		            return local1
		        endif
                
		        System.Int64 local2 = 17
		        return local2
		    endif
            
		    System.Int64 local3 = 6
		    return local3
		endif
        
		System.Int64 local4 = 5
		return local4



	Generated Pseudocode:

	Declaring Type: RootMotion.AvatarUtility
	System.Void .ctor()

		base..ctor()
		return


