# S-pulse

Which satellites are dying, and can the crowd tell before the operators say so?

In the SatNOGS ground-station network, curators mark silent satellite transmitters as inactive by hand. Until that happens, a dead transmitter stays listed as active and volunteer stations keep spending passes trying to hear it.

I want to see if the ground stations' own observations can spot that silence earlier. The goal is to estimate a daily likelihood that each active transmitter is still transmitting, taking into account that some stations are much more reliable than others. To test whether the idea holds up, I'll replay past observations against curator inactive dates and measure how early it flags silence and how often it raises false alarms, holding out re-entries and planned deorbits as a control group.

Right now the project is in early exploration (`notebooks/`), understanding the data before building the Postgres pipeline, detector, and backtest.
