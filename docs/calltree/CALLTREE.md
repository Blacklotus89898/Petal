# Call tree

Edges: solid = resolved, `?` = guessed by name, `??` = ambiguous, grey = unresolved or library.

| Entry point | Functions | Cut off |
|---|---:|---:|
| [`main.go::main`](#maingomain) | 77 | 1 |

## `main.go::main`

77 functions, 103 calls, 1 cut off by limits

```mermaid
flowchart LR
  subgraph g0["main.go"]
    n0["main<br/><small>main.go:34</small>"]
    n16["spaHandler<br/><small>main.go:187</small>"]
    n17["syncDeclaredSchedules<br/><small>main.go:160</small>"]
  end
  subgraph g1["internal/api/api.go"]
    n1["Register<br/><small>internal/api/api.go:69</small>"]
    n18["Server.requireToken<br/><small>internal/api/api.go:226</small>"]
    n32["writeError<br/><small>internal/api/api.go:248</small>"]
    n51["writeJSON<br/><small>internal/api/api.go:242</small>"]
  end
  subgraph g2["internal/executor/executor.go"]
    n2["Stub.Name<br/><small>internal/executor/executor.go:33</small>"]
    n57["Stub.Execute<br/><small>internal/executor/executor.go:36</small>"]
  end
  subgraph g3["internal/executor/secrets.go"]
    n3["Steps.ConfigureSecrets<br/><small>internal/executor/secrets.go:22</small>"]
    n62["Steps.grantFor<br/><small>internal/executor/secrets.go:35</small>"]
    n63["Steps.loadSecrets<br/><small>internal/executor/secrets.go:50</small>"]
    n64["newMasker<br/><small>internal/executor/secrets.go:108</small>"]
    n65["withMasker<br/><small>internal/executor/secrets.go:89</small>"]
  end
  subgraph g4["internal/executor/steps.go"]
    n4["NewSteps<br/><small>internal/executor/steps.go:70</small>"]
    n5["Steps.Name<br/><small>internal/executor/steps.go:97</small>"]
    n58["Steps.Execute<br/><small>internal/executor/steps.go:103</small>"]
    n66["Steps.checkout<br/><small>internal/executor/steps.go:198</small>"]
    n67["Steps.emit<br/><small>internal/executor/steps.go:410</small>"]
    n68["Steps.sweep<br/><small>internal/executor/steps.go:252</small>"]
    n69["parseArgs<br/><small>internal/executor/steps.go:421</small>"]
  end
  subgraph g5["internal/notify/notify.go"]
    n6["New<br/><small>internal/notify/notify.go:35</small>"]
    n7["Notifier.RunFinished<br/><small>internal/notify/notify.go:48</small>"]
    n19["FormatOutput<br/><small>internal/notify/notify.go:138</small>"]
    n20["Notifier.post<br/><small>internal/notify/notify.go:72</small>"]
    n34["asciiOnly<br/><small>internal/notify/notify.go:123</small>"]
    n35["truncate<br/><small>internal/notify/notify.go:107</small>"]
  end
  subgraph g6["internal/repos/repos.go"]
    n8["LoadConfig<br/><small>internal/repos/repos.go:138</small>"]
    n9["NotifiesSuccess<br/><small>internal/repos/repos.go:35</small>"]
    n21["ValidRef<br/><small>internal/repos/repos.go:120</small>"]
    n22["checkSecretNames<br/><small>internal/repos/repos.go:104</small>"]
    n74["Repo.GrantsAt<br/><small>internal/repos/repos.go:46</small>"]
  end
  subgraph g7["internal/retention/retention.go"]
    n10["Janitor.Run<br/><small>internal/retention/retention.go:51</small>"]
    n23["Janitor.Sweep<br/><small>internal/retention/retention.go:67</small>"]
    n36["Janitor.now<br/><small>internal/retention/retention.go:43</small>"]
    n37["Janitor.removeLogs<br/><small>internal/retention/retention.go:92</small>"]
    n38["Janitor.removeOrphanLogs<br/><small>internal/retention/retention.go:105</small>"]
    n53["validRunDir<br/><small>internal/retention/retention.go:133</small>"]
  end
  subgraph g8["internal/runs/store.go"]
    n11["Open<br/><small>internal/runs/store.go:90</small>"]
    n12["Store.FailOrphaned<br/><small>internal/runs/store.go:370</small>"]
    n24["migrate<br/><small>internal/runs/store.go:121</small>"]
    n25["Store.Finish<br/><small>internal/runs/store.go:217</small>"]
    n26["Store.appendEvent<br/><small>internal/runs/store.go:325</small>"]
    n28["Store.Add<br/><small>internal/runs/store.go:158</small>"]
    n33["Store.Get<br/><small>internal/runs/store.go:232</small>"]
    n41["nowRFC<br/><small>internal/runs/store.go:364</small>"]
    n45["Store.byDedupKey<br/><small>internal/runs/store.go:332</small>"]
    n46["newID<br/><small>internal/runs/store.go:356</small>"]
    n47["Store.AppendEvent<br/><small>internal/runs/store.go:320</small>"]
    n48["Store.ClaimNext<br/><small>internal/runs/store.go:189</small>"]
    n52["scanRun<br/><small>internal/runs/store.go:345</small>"]
    n75["Store.SetGitSHA<br/><small>internal/runs/store.go:226</small>"]
  end
  subgraph g9["internal/scheduler/cron.go"]
    n13["Pool.RunCronLoop<br/><small>internal/scheduler/cron.go:19</small>"]
    n27["Pool.fireDue<br/><small>internal/scheduler/cron.go:32</small>"]
    n31["NextRun<br/><small>internal/scheduler/cron.go:71</small>"]
  end
  subgraph g10["internal/scheduler/pool.go"]
    n14["NewPool<br/><small>internal/scheduler/pool.go:52</small>"]
    n15["Pool.Start<br/><small>internal/scheduler/pool.go:61</small>"]
    n29["Pool.worker<br/><small>internal/scheduler/pool.go:73</small>"]
    n49["Pool.execute<br/><small>internal/scheduler/pool.go:114</small>"]
    n50["sleep<br/><small>internal/scheduler/pool.go:138</small>"]
  end
  subgraph g11["internal/runs/schedules.go"]
    n30["Store.SyncDeclaredSchedules<br/><small>internal/runs/schedules.go:83</small>"]
    n42["Store.DueSchedules<br/><small>internal/runs/schedules.go:165</small>"]
    n43["Store.MarkScheduleRan<br/><small>internal/runs/schedules.go:183</small>"]
    n44["Store.SetScheduleEnabled<br/><small>internal/runs/schedules.go:189</small>"]
    n55["nowRFCFrom<br/><small>internal/runs/schedules.go:212</small>"]
    n56["scanSchedule<br/><small>internal/runs/schedules.go:202</small>"]
  end
  subgraph g12["internal/runs/retention.go"]
    n39["Store.Compact<br/><small>internal/runs/retention.go:75</small>"]
    n40["Store.PruneFinished<br/><small>internal/runs/retention.go:15</small>"]
    n54["Store.Exists<br/><small>internal/runs/retention.go:66</small>"]
  end
  subgraph g13["internal/executor/dag.go"]
    n59["runOutcome<br/><small>internal/executor/dag.go:40</small>"]
    n60["Steps.runSteps<br/><small>internal/executor/dag.go:67</small>"]
    n73["Steps.execStep<br/><small>internal/executor/dag.go:153</small>"]
  end
  subgraph g14["internal/executor/plan.go"]
    n61["planPayload<br/><small>internal/executor/plan.go:19</small>"]
  end
  subgraph g15["internal/pipeline/pipeline.go"]
    n70["EnvKey<br/><small>internal/pipeline/pipeline.go:513</small>"]
    n71["Get<br/><small>internal/pipeline/pipeline.go:459</small>"]
    n72["Pipeline.ResolveParams<br/><small>internal/pipeline/pipeline.go:489</small>"]
    n76["List<br/><small>internal/pipeline/pipeline.go:433</small>"]
  end
  n0 --> n1
  n0 -.->|??| n2
  n0 -.->|?| n3
  n0 --> n4
  n0 -.->|??| n5
  n0 --> n6
  n0 -.->|?| n7
  n0 --> n8
  n0 --> n9
  n0 -.->|?| n10
  n0 --> n11
  n0 -.->|?| n12
  n0 -.->|?| n13
  n0 --> n14
  n0 -.->|?| n15
  n0 --> n16
  n0 --> n17
  n1 -.->|?| n18
  n7 --> n19
  n7 --> n20
  n8 --> n21
  n8 --> n22
  n10 --> n23
  n11 --> n24
  n12 --> n25
  n12 --> n26
  n13 --> n27
  n15 -.->|?| n28
  n15 --> n29
  n17 -.->|?| n30
  n17 --> n31
  n18 --> n32
  n18 -.->|?| n33
  n20 --> n34
  n20 --> n35
  n23 --> n36
  n23 --> n37
  n23 --> n38
  n23 -.->|?| n39
  n23 -.->|?| n40
  n23 -.->|?| n28
  n25 --> n26
  n25 --> n41
  n26 --> n41
  n27 -.->|?| n42
  n27 -.->|?| n43
  n27 -.->|?| n44
  n27 -.->|?| n28
  n27 --> n31
  n28 --> n33
  n28 --> n26
  n28 --> n45
  n28 --> n46
  n28 --> n41
  n29 -.->|??| n2
  n29 -.->|??| n5
  n29 -.->|?| n47
  n29 -.->|?| n48
  n29 -.->|?| n25
  n29 --> n49
  n29 --> n50
  n32 --> n51
  n33 --> n52
  n37 --> n53
  n38 -.->|??| n2
  n38 -.->|??| n5
  n38 --> n53
  n38 -.->|?| n54
  n42 --> n55
  n42 --> n56
  n43 --> n55
  n45 --> n52
  n47 --> n26
  n48 --> n41
  n48 --> n52
  n49 -.->|??| n57
  n49 -.->|??| n58
  n57 --> n59
  n58 --> n60
  n58 --> n59
  n58 --> n61
  n58 --> n62
  n58 --> n63
  n58 --> n64
  n58 --> n65
  n58 --> n66
  n58 --> n67
  n58 --> n68
  n58 --> n69
  n58 --> n70
  n58 --> n71
  n58 -.->|?| n72
  n60 --> n73
  n60 --> n67
  n62 -.->|?| n74
  n66 --> n67
  n66 --> n21
  n66 -.->|?| n75
  n67 -.->|?| n47
  n71 --> n76
  n73 --> n67
  n76 -.->|??| n2
  n76 -.->|??| n5
  t0["+1 more"]:::faint
  n76 -.- t0
  classDef faint fill:#eee,stroke:#bbb,color:#777
```
