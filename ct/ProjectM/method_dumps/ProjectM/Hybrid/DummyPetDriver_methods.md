Type: DummyPetDriver


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DummyPetDriver
	System.Void Awake()

		UnityEngine.Animator componentInChildren = base.GetComponentInChildren<UnityEngine.Animator>()
		this._CharacterAnimator = componentInChildren



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DummyPetDriver
	System.Void AddPet(ProjectM.Hybrid.PetView pet)
		this._PetInstance = pet
		ProjectM.Hybrid.PetView _PetInstance = this._PetInstance
		System.Single rotationSpeed = _PetInstance.RotationSpeed
		this._OriginalRotaionSpeed = rotationSpeed
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DummyPetDriver
	System.Void Update()
		ulong local1 = 0
		ProjectM.Hybrid.PetView _PetInstance = this._PetInstance
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_PetInstance, local4) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Animator _CharacterAnimator = this._CharacterAnimator
		    System.Int32 _float_baseLayerAnimSpeed = ProjectM.Hybrid.DummyPetDriver._float_baseLayerAnimSpeed

		    System.Single float = _CharacterAnimator.GetFloat(_float_baseLayerAnimSpeed) //(Int32 id)
		    ProjectM.Hybrid.PetView _PetInstance2 = this._PetInstance

		    if (this._FlyMyLove_FlyFreeee != False)

		        UnityEngine.Transform transform = _PetInstance2.transform

		        UnityEngine.Transform parent = transform.parent

		        UnityEngine.Transform transform2 = base.transform

		        UnityEngine.Transform parent2 = transform2.parent

		        UnityEngine.Transform parent3 = parent2.parent

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent, parent3) //(Object x, Object y)

		        if (boolean2 != False)
		            ProjectM.Hybrid.PetView _PetInstance3 = this._PetInstance

		            UnityEngine.Transform transform3 = _PetInstance3.transform

		            UnityEngine.Transform transform4 = base.transform

		            UnityEngine.Transform parent4 = transform4.parent

		            UnityEngine.Transform parent5 = parent4.parent

		            transform3.parentInternal = parent5
		        endif
                

		        UnityEngine.Transform transform5 = base.transform

		        UnityEngine.Vector3 forward = this.forward
		        System.Single single = forward.z
		        this._Data.Direction.z = single

		        UnityEngine.Transform transform6 = base.transform

		        UnityEngine.Vector3 position = this.position
		        System.Single single2 = position.z
		        this._Data = single2

		        UnityEngine.Transform transform7 = base.transform

		        UnityEngine.Vector3 position2 = this.position
		        System.Single single3 = position2.y
		        this._Data.GroundHeight = single3
		        this._Data.EnableGroundDetection = False
		        ProjectM.Hybrid.PetView _PetInstance4 = this._PetInstance
		        System.Single _OriginalRotaionSpeed = this._OriginalRotaionSpeed
		        _PetInstance4.RotationSpeed = _OriginalRotaionSpeed
		        ProjectM.Hybrid.PetView _PetInstance5 = this._PetInstance
		        _PetInstance5.AbsoluteGoalTarget = False
		        ProjectM.Hybrid.PetView _PetInstance6 = this._PetInstance
		        UnityEngine.Animator animator = _PetInstance6.Animator
		        ulong local54 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(animator, local54) //(Object x, Object y)

		        if (boolean3 == False)
                    goto INSN_1824F4AE3
                endif
		        ProjectM.Hybrid.PetView _PetInstance7 = this._PetInstance

		        if (_PetInstance7.StupidUglyPet != False)
                    goto INSN_1824F4AE3
                endif
		        UnityEngine.Animator animator2 = _PetInstance7.Animator
		        ulong local59 = 0
		        System.Int32 _bool_idle = ProjectM.Hybrid.DummyPetDriver._bool_idle

		        animator2.SetBool(_bool_idle, local59) //(Int32 id, Boolean value)

		        INSN_1824F4AE3:
		        ProjectM.Hybrid.PetView _PetInstance8 = this._PetInstance
		        this._LockedAtShoulder = False
		        UnityEngine.Animator animator3 = _PetInstance8.Animator
		        ulong local64 = 0

		        System.Boolean boolean4 = UnityEngine.Object.op_Inequality(animator3, local64) //(Object x, Object y)

		        if (boolean4 == False)
                    goto INSN_1824F5357
                endif
		        ProjectM.Hybrid.PetView _PetInstance9 = this._PetInstance

		        if (_PetInstance9.StupidUglyPet != False)
                    goto INSN_1824F5357
                endif
		        UnityEngine.Animator animator4 = _PetInstance9.Animator
		        ulong local69 = 0
		        System.Int32 _bool_lockedAtShoulder = ProjectM.Hybrid.DummyPetDriver._bool_lockedAtShoulder

		        animator4.SetBool(_bool_lockedAtShoulder, local69) //(Int32 id, Boolean value)
		    else
		        UnityEngine.Transform transformToMove = _PetInstance2.TransformToMove

		        UnityEngine.Vector3 position3 = _CharacterAnimator.position
		        UnityEngine.Transform shoulderPoint = this.ShoulderPoint

		        UnityEngine.Vector3 position4 = _CharacterAnimator.position

		        System.Single magnitude = _CharacterAnimator.magnitude

		        if (magnitude > 0.25)

		            if (this._LockedAtShoulder == False)

		                UnityEngine.Transform transform8 = base.transform

		                UnityEngine.Vector3 forward2 = this.forward
		                System.Single single4 = forward2.z
		                this._Data.Direction.z = single4
		                UnityEngine.Transform shoulderPoint2 = this.ShoulderPoint

		                UnityEngine.Vector3 position5 = this.position
		                System.Single single5 = position5.z
		                this._Data = single5

		                UnityEngine.Transform transform9 = base.transform

		                UnityEngine.Vector3 position6 = this.position
		                System.Single single6 = position6.y
		                this._Data.GroundHeight = single6
		                this._Data.EnableGroundDetection = False
		                ProjectM.Hybrid.PetView _PetInstance10 = this._PetInstance
		                System.Single _OriginalRotaionSpeed2 = this._OriginalRotaionSpeed
		                System.Single local97 = _OriginalRotaionSpeed2 * this.DockingRotationSpeedMultiplier
		                _PetInstance10.RotationSpeed = local97
		                ProjectM.Hybrid.PetView _PetInstance11 = this._PetInstance
		                _PetInstance11.AbsoluteGoalTarget = True
		                ProjectM.Hybrid.PetView _PetInstance12 = this._PetInstance
		                _PetInstance12.GameplayUseAbsoluteTransformation = False
		                ProjectM.Hybrid.PetView _PetInstance13 = this._PetInstance
		                UnityEngine.Animator animator5 = _PetInstance13.Animator
		                ulong local103 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Inequality(animator5, local103) //(Object x, Object y)

		                if (boolean5 == False)
                            goto INSN_1824F5357
                        endif
		                ProjectM.Hybrid.PetView _PetInstance14 = this._PetInstance

		                if (_PetInstance14.StupidUglyPet != False)
                            goto INSN_1824F5357
                        endif
		                UnityEngine.Animator animator6 = _PetInstance14.Animator
		                ulong local108 = 0
		                System.Int32 _bool_idle2 = ProjectM.Hybrid.DummyPetDriver._bool_idle

		                animator6.SetBool(_bool_idle2, local108) //(Int32 id, Boolean value)
		            else

		                if (magnitude > 0.009999999776482582)

		                    if (this._LockedAtShoulder == False)
		                        ProjectM.Hybrid.PetView _PetInstance15 = this._PetInstance
		                        UnityEngine.Transform transformToMove2 = _PetInstance15.TransformToMove

		                        UnityEngine.Vector3 forward3 = _CharacterAnimator.forward

		                        UnityEngine.Transform transform10 = base.transform

		                        UnityEngine.Vector3 forward4 = this.forward
		                        ulong local120 = 0

		                        System.Single deltaTime = UnityEngine.Time.deltaTime
		                        ulong local123 = 0

		                        UnityEngine.Vector3 vector3 = UnityEngine.Vector3.RotateTowards()
		                        System.Single single7 = vector3.z
		                        this._Data.Direction.z = single7
		                        ProjectM.Hybrid.PetView _PetInstance16 = this._PetInstance
		                        UnityEngine.Transform transformToMove3 = _PetInstance16.TransformToMove

		                        UnityEngine.Vector3 position7 = local120.position
		                        UnityEngine.Transform shoulderPoint3 = this.ShoulderPoint

		                        UnityEngine.Vector3 position8 = local120.position
		                        ulong local136 = 0

		                        System.Single deltaTime2 = UnityEngine.Time.deltaTime
		                        deltaTime = deltaTime2

		                        UnityEngine.Vector3 vector32 = UnityEngine.Vector3.MoveTowards()
		                        System.Single single8 = vector32.z
		                        this._Data = single8

		                        UnityEngine.Transform transform11 = base.transform

		                        UnityEngine.Vector3 position9 = this.position
		                        System.Single single9 = position9.y
		                        this._Data.GroundHeight = single9
		                        this._Data.EnableGroundDetection = local123
		                        ProjectM.Hybrid.PetView _PetInstance17 = this._PetInstance
		                        _PetInstance17.AbsoluteGoalTarget = local123
		                        ProjectM.Hybrid.PetView _PetInstance18 = this._PetInstance
		                        _PetInstance18.GameplayUseAbsoluteTransformation = True
		                        ProjectM.Hybrid.PetView _PetInstance19 = this._PetInstance
		                        System.Single _OriginalRotaionSpeed3 = this._OriginalRotaionSpeed
		                        _PetInstance19.RotationSpeed = _OriginalRotaionSpeed3
		                        ProjectM.Hybrid.PetView _PetInstance20 = this._PetInstance
		                        UnityEngine.Animator animator7 = _PetInstance20.Animator
		                        ulong local153 = 0

		                        System.Boolean boolean6 = UnityEngine.Object.op_Inequality(animator7, local153) //(Object x, Object y)

		                        if (boolean6 == False)
                                    goto INSN_1824F5357
                                endif
		                        ProjectM.Hybrid.PetView _PetInstance21 = this._PetInstance

		                        if (_PetInstance21.StupidUglyPet != local123)
                                    goto INSN_1824F5357
                                endif
		                        UnityEngine.Animator animator8 = _PetInstance21.Animator
		                        System.Int32 _bool_idle3 = ProjectM.Hybrid.DummyPetDriver._bool_idle

		                        animator8.SetBool(_bool_idle3, True) //(Int32 id, Boolean value)
		                    else

		                        UnityEngine.Transform transform12 = base.transform

		                        UnityEngine.Vector3 forward5 = this.forward
		                        System.Single single10 = forward5.z
		                        this._Data.Direction.z = single10
		                        UnityEngine.Transform shoulderPoint4 = this.ShoulderPoint

		                        UnityEngine.Vector3 position10 = this.position
		                        System.Single single11 = position10.z
		                        this._Data = single11

		                        UnityEngine.Transform transform13 = base.transform

		                        UnityEngine.Vector3 position11 = this.position
		                        System.Single single12 = position11.y
		                        this._Data.GroundHeight = single12
		                        this._Data.EnableGroundDetection = False
		                        ProjectM.Hybrid.PetView _PetInstance22 = this._PetInstance
		                        _PetInstance22.AbsoluteGoalTarget = False
		                        ProjectM.Hybrid.PetView _PetInstance23 = this._PetInstance
		                        _PetInstance23.GameplayUseAbsoluteTransformation = True
		                        ProjectM.Hybrid.PetView _PetInstance24 = this._PetInstance
		                        System.Single _OriginalRotaionSpeed4 = this._OriginalRotaionSpeed
		                        _PetInstance24.RotationSpeed = _OriginalRotaionSpeed4
		                        ProjectM.Hybrid.PetView _PetInstance25 = this._PetInstance
		                        UnityEngine.Animator animator9 = _PetInstance25.Animator
		                        ulong local180 = 0

		                        System.Boolean boolean7 = UnityEngine.Object.op_Inequality(animator9, local180) //(Object x, Object y)

		                        if (boolean7 != False)
		                            ProjectM.Hybrid.PetView _PetInstance26 = this._PetInstance

		                            if (_PetInstance26.StupidUglyPet == False)
		                                UnityEngine.Animator animator10 = _PetInstance26.Animator
		                                System.Int32 _bool_idle4 = ProjectM.Hybrid.DummyPetDriver._bool_idle

		                                animator10.SetBool(_bool_idle4, True) //(Int32 id, Boolean value)
		                            endif
                                    
		                            ProjectM.Hybrid.PetView _PetInstance27 = this._PetInstance
		                            this._LockedAtShoulder = True
		                            UnityEngine.Animator animator11 = _PetInstance27.Animator
		                            ulong local189 = 0

		                            System.Boolean boolean8 = UnityEngine.Object.op_Inequality(animator11, local189) //(Object x, Object y)

		                            if (boolean8 == False)
                                        goto INSN_1824F5292
                                    endif
		                            ProjectM.Hybrid.PetView _PetInstance28 = this._PetInstance

		                            if (_PetInstance28.StupidUglyPet != False)
                                        goto INSN_1824F5292
                                    endif
		                            UnityEngine.Animator animator12 = _PetInstance28.Animator
		                            System.Int32 _bool_lockedAtShoulder2 = ProjectM.Hybrid.DummyPetDriver._bool_lockedAtShoulder

		                            animator12.SetBool(_bool_lockedAtShoulder2, True) //(Int32 id, Boolean value)

		                            INSN_1824F5292:
		                            ProjectM.Hybrid.PetView _PetInstance29 = this._PetInstance

		                            UnityEngine.Transform transform14 = _PetInstance29.transform

		                            UnityEngine.Transform parent6 = transform14.parent

		                            UnityEngine.Transform transform15 = base.transform

		                            UnityEngine.Transform parent7 = transform15.parent

		                            System.Boolean boolean9 = UnityEngine.Object.op_Inequality(parent6, parent7) //(Object x, Object y)

		                            if (boolean9 == False)
                                        goto INSN_1824F5357
                                    endif
		                            ProjectM.Hybrid.PetView _PetInstance30 = this._PetInstance

		                            UnityEngine.Transform transform16 = _PetInstance30.transform

		                            UnityEngine.Transform transform17 = base.transform

		                            UnityEngine.Transform parent8 = transform17.parent

		                            transform16.parentInternal = parent8
		                        endif
                                
		                        UnityEngine.Animator _CharacterAnimator2 = this._CharacterAnimator
		                        System.Int32 _bool_isInCombat = ProjectM.Hybrid.DummyPetDriver._bool_isInCombat

		                        System.Boolean bool = _CharacterAnimator2.GetBool(_bool_isInCombat) //(Int32 id)
		                        this._Data = bool
		                        ProjectM.Hybrid.PetView _PetInstance31 = this._PetInstance

		                        _PetInstance31.UpdatePet()
		                        ProjectM.Hybrid.PetView _PetInstance32 = this._PetInstance

		                        if (_PetInstance32.StupidUglyPet != False)
                                    goto INSN_1824F53DF
                                endif
		                        System.Int32 99 = 99

		                        System.Boolean keyDownInt = UnityEngine.Input.GetKeyDownInt(99) //(KeyCode key)

		                        if (keyDownInt == False)
                                    goto INSN_1824F53DF
                                endif
		                        System.Boolean local223 = this._FlyMyLove_FlyFreeee == False
		                        this._FlyMyLove_FlyFreeee = local223

		                        INSN_1824F53DF:
		                    endif
                            
		                    return
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DummyPetDriver
	System.Void .ctor()
		this.DockSpeed = 4
		this.DockingRotationSpeedMultiplier = 2
		this.DockingStageTwoSpeedMultiplier = 18
		this._FlyMyLove_FlyFreeee = True

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.DummyPetDriver
	static System.Void .cctor()

		System.Int32 int32 = UnityEngine.Animator.StringToHash("bool_idle") //(String name)
		ProjectM.Hybrid.DummyPetDriver._bool_idle = int32

		System.Int32 int322 = UnityEngine.Animator.StringToHash("float_baseLayerAnimSpeed") //(String name)
		ProjectM.Hybrid.DummyPetDriver._float_baseLayerAnimSpeed = int322

		System.Int32 int323 = UnityEngine.Animator.StringToHash("bool_lockedAtShoulder") //(String name)
		ProjectM.Hybrid.DummyPetDriver._bool_lockedAtShoulder = int323

		System.Int32 int324 = UnityEngine.Animator.StringToHash("bool_isInCombat") //(String name)
		ProjectM.Hybrid.DummyPetDriver._bool_isInCombat = int324
		return


