Type: HybridModelBonesComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBonesComponent
	System.Void Reset()

		this.AutoFind()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBonesComponent
	System.Void AutoFind()
		System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelBonesComponent/HybridBone> list = new System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelBonesComponent/HybridBone>()

		list..ctor()

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.Transform[] componentsInChildren = ProjectM.GetComponentUtility.GetComponentsInChildren<UnityEngine.Transform>(gameObject) //(GameObject gameObject)
		System.String[] local5 = new System.String[3]

		if ("Head_JNT" != 0)

		    if ("Head_JNT" == 0)
                goto INSN_184AC7A44
            endif
		endif
        
		local5[0] = "Head_JNT"

		if ("Visir_JNT" == 0)
            goto INSN_184AC701A
        endif

		if ("Visir_JNT" == 0)
            goto INSN_184AC7A64
        endif

		INSN_184AC701A:
		local5[1] = "Visir_JNT"

		if ("NeckHead02_JNT" == 0)
            goto INSN_184AC705E
        endif

		if ("NeckHead02_JNT" == 0)
            goto INSN_184AC7A84
        endif

		INSN_184AC705E:
		local5[2] = "NeckHead02_JNT"
		ulong local6 = 0
		System.Int32 1 = 1

		this.AddBoneIfExist(componentsInChildren, list, 1, local5) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.Int32 1 = 1
		System.String[] local7 = new System.String[0]

		if ("Left_Wrist_JNT" == 0)
            goto INSN_184AC70DD
        endif

		if (local7 == 0)
            goto INSN_184AC7AA4
        endif

		INSN_184AC70DD:
		local7[0] = "Left_Wrist_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 2, local7) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local8 = new System.String[1]

		if ("Right_Wrist_JNT" == 0)
            goto INSN_184AC715C
        endif

		if (local8 == 0)
            goto INSN_184AC7AC4
        endif

		INSN_184AC715C:
		local8[0] = "Right_Wrist_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 3, local8) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local9 = new System.String[1]

		if ("Left_Ankle_JNT" == 0)
            goto INSN_184AC71DB
        endif

		if (local9 == 0)
            goto INSN_184AC7AE4
        endif

		INSN_184AC71DB:
		local9[0] = "Left_Ankle_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 4, local9) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local10 = new System.String[1]

		if ("Right_Ankle_JNT" == 0)
            goto INSN_184AC725A
        endif

		if (local10 == 0)
            goto INSN_184AC7B04
        endif

		INSN_184AC725A:
		local10[0] = "Right_Ankle_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 5, local10) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local11 = new System.String[1]

		if ("Weapon01_JNT" == 0)
            goto INSN_184AC72D9
        endif

		if (local11 == 0)
            goto INSN_184AC7B24
        endif

		INSN_184AC72D9:
		local11[0] = "Weapon01_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 6, local11) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local12 = new System.String[1]

		if ("Weapon02_JNT" == 0)
            goto INSN_184AC7358
        endif

		if (local12 == 0)
            goto INSN_184AC7B44
        endif

		INSN_184AC7358:
		local12[0] = "Weapon02_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 7, local12) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local13 = new System.String[1]

		if ("Chest_JNT" == 0)
            goto INSN_184AC73D7
        endif

		if (local13 == 0)
            goto INSN_184AC7B64
        endif

		INSN_184AC73D7:
		local13[0] = "Chest_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 11, local13) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local14 = new System.String[1]

		if ("Neck01_JNT" == 0)
            goto INSN_184AC7456
        endif

		if (local14 == 0)
            goto INSN_184AC7B84
        endif

		INSN_184AC7456:
		local14[0] = "Neck01_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 12, local14) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local15 = new System.String[1]

		if ("Gut_JNT" == 0)
            goto INSN_184AC74D5
        endif

		if (local15 == 0)
            goto INSN_184AC7BA4
        endif

		INSN_184AC74D5:
		local15[0] = "Gut_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 13, local15) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local16 = new System.String[1]

		if ("Pelvis_JNT" == 0)
            goto INSN_184AC7554
        endif

		if (local16 == 0)
            goto INSN_184AC7BC4
        endif

		INSN_184AC7554:
		local16[0] = "Pelvis_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 14, local16) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local17 = new System.String[1]

		if ("Left_Hip_JNT" == 0)
            goto INSN_184AC75D3
        endif

		if (local17 == 0)
            goto INSN_184AC7BE4
        endif

		INSN_184AC75D3:
		local17[0] = "Left_Hip_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 15, local17) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local18 = new System.String[1]

		if ("Left_Knee_JNT" == 0)
            goto INSN_184AC7652
        endif

		if (local18 == 0)
            goto INSN_184AC7C04
        endif

		INSN_184AC7652:
		local18[0] = "Left_Knee_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 16, local18) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local19 = new System.String[1]

		if ("Right_Hip_JNT" == 0)
            goto INSN_184AC76D1
        endif

		if (local19 == 0)
            goto INSN_184AC7C24
        endif

		INSN_184AC76D1:
		local19[0] = "Right_Hip_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 17, local19) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local20 = new System.String[1]

		if ("Right_Knee_JNT" == 0)
            goto INSN_184AC7750
        endif

		if (local20 == 0)
            goto INSN_184AC7C44
        endif

		INSN_184AC7750:
		local20[0] = "Right_Knee_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 18, local20) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local21 = new System.String[1]

		if ("Left_Shoulder_JNT" == 0)
            goto INSN_184AC77CF
        endif

		if (local21 == 0)
            goto INSN_184AC7C64
        endif

		INSN_184AC77CF:
		local21[0] = "Left_Shoulder_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 19, local21) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local22 = new System.String[1]

		if ("Left_Elbow_JNT" == 0)
            goto INSN_184AC784E
        endif

		if (local22 == 0)
            goto INSN_184AC7C84
        endif

		INSN_184AC784E:
		local22[0] = "Left_Elbow_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 20, local22) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local23 = new System.String[1]

		if ("Right_Shoulder_JNT" == 0)
            goto INSN_184AC78CD
        endif

		if (local23 == 0)
            goto INSN_184AC7CA4
        endif

		INSN_184AC78CD:
		local23[0] = "Right_Shoulder_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 21, local23) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local24 = new System.String[1]

		if ("Right_Elbow_JNT" == 0)
            goto INSN_184AC794C
        endif

		if (local24 == 0)
            goto INSN_184AC7CC4
        endif

		INSN_184AC794C:
		local24[0] = "Right_Elbow_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 22, local24) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)
		System.String[] local25 = new System.String[1]

		if ("Effect01_JNT" == 0)
            goto INSN_184AC79CB
        endif

		if (local25 == 0)
            goto INSN_184AC7CE4
        endif

		INSN_184AC79CB:
		local25[0] = "Effect01_JNT"

		this.AddBoneIfExist(componentsInChildren, list, 8, local25) //(Transform[] transforms, List`1 bones, HybridBoneEnum boneEnum, String[] names)

		ProjectM.Hybrid.HybridModelBonesComponent/HybridBone[] hybridBoneArray = list.ToArray()
		this.Bones = hybridBoneArray
		throw new System.NullReferenceException()

		INSN_184AC7A44:

		INSN_184AC7A64:

		INSN_184AC7A84:

		INSN_184AC7AA4:

		INSN_184AC7AC4:

		INSN_184AC7AE4:

		INSN_184AC7B04:

		INSN_184AC7B24:

		INSN_184AC7B44:

		INSN_184AC7B64:

		INSN_184AC7B84:

		INSN_184AC7BA4:

		INSN_184AC7BC4:

		INSN_184AC7BE4:

		INSN_184AC7C04:

		INSN_184AC7C24:

		INSN_184AC7C44:

		INSN_184AC7C64:

		INSN_184AC7C84:

		INSN_184AC7CA4:

		INSN_184AC7CC4:

		INSN_184AC7CE4:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBonesComponent
	System.Void AddBoneIfExist(UnityEngine.Transform[] transforms, System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelBonesComponent/HybridBone> bones, Stunlock.Sequencer.HybridBoneEnum boneEnum, System.String[] names)
		System.Int32 local6 = boneEnum.value__
		ulong local7 = 0
		ulong local8 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == local6)
		        ulong local14 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local7, local14) //(Object x, Object y)

		        if (boolean2 != False)
		            local8 += 1
		        else
		            local8 += 1
		            ulong local18 = 0
		        endif
                

		        .Dispose()

		        if (constant24 != 0)
                    goto INSN_184AC6D9A
                endif

		        if (local8 == 0)
                    goto INSN_184AC6CB0
                endif
		        System.Int32 -1 = 4294967295

		        if ( == 160)
                    goto INSN_184AC6D81
                endif

		        INSN_184AC6CB0:

		        System.String name = .name

		        [instruction error - managed method being called is null]

		        if (name != 0)
                    goto INSN_184AC6D3C
                endif
		        local18 += 1
		    endwhile
            
		    goto INSN_184AC6DD1
            
		    local18 += 1
		endwhile
        
		goto INSN_184AC6D81
        

		.Add()

		INSN_184AC6D81:
		return
		throw new System.NullReferenceException()

		INSN_184AC6D9A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelBonesComponent
	System.Void .ctor()
		ulong local1 = 0
		ProjectM.Hybrid.HybridModelBonesComponent/HybridBone[] local2 = new ProjectM.Hybrid.HybridModelBonesComponent/HybridBone[local1]
		this.Bones = local2

		base..ctor()
		return


