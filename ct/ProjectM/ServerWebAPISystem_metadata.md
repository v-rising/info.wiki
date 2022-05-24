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
		File Offset 0x02122790
		Ram Offset 0x182123990
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02122B50
		Ram Offset 0x182123d50
		Virtual Method Slot: 9

	Method: ConsoleCommand:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02122610
		Ram Offset 0x182123810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
	Method: SetupWebAPI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02122C80
		Ram Offset 0x182123e80
		Virtual Method Slot: 65535

	Method: OnMetricSnapshot:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02122C30
		Ram Offset 0x182123e30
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
		File Offset 0x02122670
		Ram Offset 0x182123870
		Virtual Method Slot: 13

	Method: HandleConsoleCommands:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02122670
		Ram Offset 0x182123870
		Virtual Method Slot: 65535

	Method: TryBuildPrometheusResponse:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x021231C0
		Ram Offset 0x1821243c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sb
			Type: System.Text.StringBuilder
			Default Value: 
	Method: AppendGauge:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02121E10
		Ram Offset 0x182123010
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
		File Offset 0x02121D70
		Ram Offset 0x182122f70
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
		File Offset 0x02121C30
		Ram Offset 0x182122e30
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
		File Offset 0x02121CD0
		Ram Offset 0x182122ed0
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
		File Offset 0x02121F00
		Ram Offset 0x182123100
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
		File Offset 0x021222B0
		Ram Offset 0x1821234b0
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
		File Offset 0x02121E30
		Ram Offset 0x182123030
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
		File Offset 0x02122570
		Ram Offset 0x182123770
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
		File Offset 0x02122430
		Ram Offset 0x182123630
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
		File Offset 0x021224D0
		Ram Offset 0x1821236d0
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
