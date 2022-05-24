Type: ProjectM.ServerWebAPISystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _GameVersion
		Type: GameVersion
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _MetricListenerId
		Type: StunMetrics.DataId
		Offset in Defining Type: 0x24
		Has Default: False

	Field: _HttpReceiveService
		Type: ProjectM.Network.HttpServiceReceiveThread
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ConsoleCommands
		Type: System.Collections.Concurrent.ConcurrentQueue`1<System.String>
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: _MetricSnapshot
		Type: StunMetrics.Reporting.MetricSnapshot
		Offset in Defining Type: 0xFFFFFFFF80000000
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048C9530
		Ram Offset 0x1848ca130
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048C98F0
		Ram Offset 0x1848ca4f0
		Virtual Method Slot: 9

	Method: ConsoleCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C93B0
		Ram Offset 0x1848c9fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
	Method: SetupWebAPI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C9A20
		Ram Offset 0x1848ca620
		Virtual Method Slot: 65535

	Method: OnMetricSnapshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C99D0
		Ram Offset 0x1848ca5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listenerId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: snapshot
			Type: StunMetrics.Reporting.MetricSnapshot
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x048C9410
		Ram Offset 0x1848ca010
		Virtual Method Slot: 13

	Method: HandleConsoleCommands:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C9410
		Ram Offset 0x1848ca010
		Virtual Method Slot: 65535

	Method: TryBuildPrometheusResponse:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x048C9F60
		Ram Offset 0x1848cab60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
	Method: AppendGauge:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C8BB0
		Ram Offset 0x1848c97b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: gaugeName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: suffix
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: gaugeData
			Type: StunMetrics.Reporting.GaugeSnapshot
			Default Value: 
	Method: AppendGauge:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C8B10
		Ram Offset 0x1848c9710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: gaugeName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: suffix
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: value
			Type: System.Double
			Default Value: 
	Method: AppendCounter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C89D0
		Ram Offset 0x1848c95d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: counterName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: suffix
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: counterData
			Type: StunMetrics.Reporting.CounterSnapshot
			Default Value: 
	Method: AppendCounter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C8A70
		Ram Offset 0x1848c9670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: counterName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: suffix
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: AppendHistogram:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C8CA0
		Ram Offset 0x1848c98a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: histogramName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: suffix
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: histogramData
			Type: StunMetrics.Reporting.HistogramSnapshot
			Default Value: 
	Method: AppendMeter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C9050
		Ram Offset 0x1848c9c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: meterName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: suffix
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: meterData
			Type: StunMetrics.Reporting.MeterSnapshot/Data
			Default Value: 
	Method: AppendHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C8BD0
		Ram Offset 0x1848c97d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: type
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: key
			Type: System.String
			Default Value: 
	Method: AppendValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C9310
		Ram Offset 0x1848c9f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Double
			Default Value: 
	Method: AppendValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C91D0
		Ram Offset 0x1848c9dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.String
			Default Value: 
	Method: AppendValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x048C9270
		Ram Offset 0x1848c9e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
		Parameter 1:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
