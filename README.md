# SIKES-DAQUESTAR#property strict
#property version   "1.002"
#property description "DAQUESTAR SNIPER - configurable, closed-bar MT5 implementation"
#property copyright "DAQUESTAR"

#include <Trade/Trade.mqh>

enum ENUM_BELLY_MODE
  {
   BELLY_STRICT_H1_M15=0,
   BELLY_M15_H1_FILTER=1,
   BELLY_M15_INDEPENDENT=2
  };

enum ENUM_BELLY_RISK_MODE
  {
   BELLY_RISK_CONSERVATIVE=0,
   BELLY_RISK_BALANCED=1,
   BELLY_RISK_AGGRESSIVE=2
  };

enum ENUM_SIGNAL_SENSITIVITY
  {
   SIGNAL_SENSITIVITY_CONSERVATIVE=0,
   SIGNAL_SENSITIVITY_BALANCED=1,
   SIGNAL_SENSITIVITY_AGGRESSIVE=2
  };

enum ENUM_TRADING_STRATEGY_MODE
  {
   STRATEGY_BELLY_ONLY=0,
   STRATEGY_SPIKE_ONLY=1,
   STRATEGY_ANTI_SPIKE_ONLY=2,
   STRATEGY_BELLY_SPIKE=3,
   STRATEGY_BELLY_ANTI_SPIKE=4,
   STRATEGY_SPIKE_ANTI_SPIKE=5,
   STRATEGY_ALL=6
  };

enum ENUM_SIGNAL_STRATEGY
  {
   SIGNAL_STRATEGY_NONE=0,
   SIGNAL_STRATEGY_BELLY,
   SIGNAL_STRATEGY_SPIKE,
   SIGNAL_STRATEGY_ANTI_SPIKE
  };

enum ENUM_TRADE_STYLE
  {
   TRADE_STYLE_SCALP=0,
   TRADE_STYLE_INTRADAY=1,
   TRADE_STYLE_HOLD=2
  };

enum ENUM_BELLY_DIRECTION
  {
   BELLY_NONE=0,
   BELLY_BUY=1,
   BELLY_SELL=-1
  };

enum ENUM_SPIKE_STATE
  {
   SPIKE_STATE_NORMAL=0,
   SPIKE_STATE_WATCH,
   SPIKE_STATE_DEVELOPING,
   SPIKE_STATE_CONFIRMED,
   SPIKE_STATE_ENTRY_READY,
   SPIKE_STATE_TRADE_EXECUTED,
   SPIKE_STATE_EXHAUSTED,
   SPIKE_STATE_COMPLETED,
   SPIKE_STATE_INVALIDATED,
   SPIKE_STATE_EXPIRED
  };

enum ENUM_BELLY_PATTERN
  {
   PATTERN_NONE=0,
   PATTERN_BULL_HARAMI,
   PATTERN_BULL_CROSS,
   PATTERN_BULL_ENGULFING,
   PATTERN_BULL_PIERCING,
   PATTERN_MORNING_STAR,
   PATTERN_DARK_CLOUD,
   PATTERN_BEAR_CROSS,
   PATTERN_BEAR_ENGULFING,
   PATTERN_BEAR_HARAMI,
   PATTERN_HAMMER_AFTER_RETEST
  };

struct BellyZone
  {
   bool     supply;
   double   lower;
   double   upper;
   datetime origin;
   int      strength;
   bool     fresh;
   bool     active;
  };

struct BellySignal
  {
   ENUM_BELLY_DIRECTION direction;
   ENUM_BELLY_PATTERN   pattern;
   datetime             bar_time;
   int                  strength;
   int                  zone_index;
   ENUM_SIGNAL_STRATEGY strategy;
  };

struct ScannerRow
  {
   string symbol;
   datetime bar_time;
   string h1_text;
   string m15_text;
   string signal_text;
   string strategy_text;
   string zone_text;
   string status;
   string spike_text;
   string reason;
   datetime signal_time;
   ENUM_TIMEFRAMES signal_timeframe;
   int    score;
   ENUM_BELLY_DIRECTION direction;
   ulong execution_order;
   ulong execution_deal;
   ulong execution_position;
   double execution_price;
   double execution_stop;
   double execution_target;
   double execution_target1;
   double execution_target2;
   double execution_volume;
   datetime execution_time;
  };

struct SpikeMonitor
  {
   string symbol;
   ENUM_TIMEFRAMES timeframe;
   ENUM_SPIKE_STATE state;
   ENUM_BELLY_DIRECTION direction;
   int score;
   datetime bar_time;
   datetime state_time;
   double last_tick_price;
   double last_tick_delta;
   double current_price;
   double current_atr;
   double current_range;
   ulong last_tick_time_msc;
   int consecutive_ticks;
  };

struct TradeCandidate
  {
   string symbol;
   int    score;
   ENUM_TIMEFRAMES timeframe;
   BellySignal signal;
   BellyZone zone;
  };

struct TradeExecution
  {
   bool valid;
   string signal_id;
   string symbol;
   ENUM_TIMEFRAMES timeframe;
   ENUM_SIGNAL_STRATEGY strategy;
   ENUM_BELLY_DIRECTION direction;
   ENUM_BELLY_PATTERN pattern;
   string signal_name;
   ulong order;
   ulong deal;
   ulong position_id;
   ulong position_ticket;
   uint retcode;
   double entry;
   double stop;
   double target;
   double target1;
   double target2;
   double volume;
   double floating;
   datetime time;
   datetime signal_bar_time;
   bool position_open;
   ENUM_TRADE_STYLE style;
  };

input group "Strategy and timeframes"
input ENUM_TRADING_STRATEGY_MODE InpStrategyMode=STRATEGY_ALL;
input bool InpEnableBellyStrategy=true;
input bool InpEnableSpikeStrategy=true;
input bool InpEnableAntiSpikeStrategy=true;
input ENUM_BELLY_MODE InpMode=BELLY_M15_H1_FILTER;
input ENUM_SIGNAL_SENSITIVITY InpSignalSensitivity=SIGNAL_SENSITIVITY_BALANCED;
input ENUM_TIMEFRAMES InpEntryTimeframe=PERIOD_M1;
input ENUM_TIMEFRAMES InpConfirmationTimeframe=PERIOD_H1;
input bool InpEnableMultiTimeframeEntries=false;
input bool InpEnableM15Entries=true;
input bool InpEnableH1Confirmation=true;
input bool InpTradeNormalSignals=true;
input bool InpTradeStrongSignalsOnly=false;
input bool InpEnablePredictiveSpikeEntries=false;
input int InpMinimumCandlesBetweenSignals=5;
input int InpPredictiveSpikeArrowScore=90;
input double InpMinimumTrendADX=25.0;
input double InpTrendMinimumSeparationATR=0.10;
input int InpTrendArrowCooldownCandles=5;
input bool InpEnableTrendContinuationEntries=false;
input bool InpEnableReversalSignals=true;
input bool InpEnableReversalEntries=true;
input int InpMaximumStructureLevels=12;
input int InpStructureLookbackBars=600;
input int InpMaximumReactionZones=3;
input double InpEqualLevelToleranceATR=0.08;
input bool InpEnableSupplyDemand=true;
input bool InpEnableBuy=true;
input bool InpEnableSell=true;
input bool InpVisualOnly=false;
input bool InpAutoTrading=true;
input bool InpAllowOppositeStrategyPositions=false;
input bool InpOpenSignalCharts=true;
input int InpPendingSignalExpiryBars=1;
input bool InpEnableTradeSound=true;
input string InpTradeSoundFile="ok.wav";
input bool InpEnablePushNotifications=false;
input bool InpEnableEmailNotifications=false;
input bool InpShowTradeInfoPanel=false;
input double InpEarlySpikeWarningATR=1.25;
input double InpDevelopingSpikeWarningATR=1.75;
input double InpStrongSpikeWarningATR=2.25;
input int InpSpikeWatchScore=30;
input int InpSpikeDevelopingScore=50;
input int InpSpikeConfirmedScore=65;
input int InpSpikeVeryStrongScore=90;
input int InpScalpStrengthMaximum=3;
input int InpHoldStrengthMinimum=7;
input double InpScalpTargetMultiplier=0.75;
input double InpHoldTargetMultiplier=1.5;

input group "Candlestick patterns"
input bool InpBullHarami=true;
input bool InpBullCross=true;
input bool InpBullEngulfing=true;
input bool InpBullPiercing=true;
input bool InpMorningStar=true;
input bool InpDarkCloud=true;
input bool InpBearCross=true;
input bool InpBearEngulfing=true;
input bool InpBearHarami=true;
input bool InpHammerAfterRetest=true;
input double InpDojiBodyPercent=10.0;
input double InpEngulfTolerancePoints=1.0;
input double InpPiercingTolerancePercent=2.0;

input group "Spike and anti-spike detection"
input double InpSpikeRangeATR=2.5;
input double InpSpikeBodyRangePercent=60.0;
input double InpSpikeHistoryRangeMultiplier=2.0;
input double InpSpikeWickRangePercent=55.0;
input double InpAntiSpikeWickRatio=1.5;
input bool InpSpikeRequireH1Direction=true;
input bool InpAntiSpikeRequireH1Reversal=true;
input double InpSpikeRiskPercent=0.25;
input double InpAntiSpikeRiskPercent=0.25;

input group "Zone detection"
input int InpZoneLookbackBars=240;
input int InpPivotLeftRight=3;
input int InpDisplacementBars=3;
input double InpDisplacementATR=1.25;
input double InpZoneMaxWidthATR=1.5;
input int InpZoneMaxAgeBars=160;
input int InpMinimumZoneStrength=2;
input int InpMaximumZonesPerSide=8;
input bool InpRequireFreshZone=false;

input group "Risk and trade management"
input ENUM_BELLY_RISK_MODE InpRiskMode=BELLY_RISK_CONSERVATIVE;
input double InpRiskPercent=0.50;
input double InpBellyRiskPercent=0.50;
input bool InpUseFixedLot=false;
input double InpFixedLot=0.01;
input int InpMaximumOpenTrades=2;
input int InpMaximumTradesPerSymbol=1;
input int InpMaximumPositionsPerStrategy=2;
input int InpMaximumScalpTrades=2;
input int InpMaximumHoldingTrades=2;
input double InpMaximumDailyLossPercent=3.0;
input double InpMaximumDailyDrawdownPercent=5.0;
input double InpMaximumSpreadPoints=30.0;
input double InpMinimumRiskReward=2.0;
input bool InpEnableBreakEven=true;
input double InpBreakEvenAtR=1.0;
input bool InpEnableTrailingStop=true;
input double InpTrailingATRMultiplier=1.5;
input double InpTP1RiskReward=1.0;
input double InpTP2RiskReward=2.0;
input double InpTP3RiskReward=3.0;
input double InpTP1AllocationPercent=30.0;
input double InpTP2AllocationPercent=30.0;
input double InpTP3AllocationPercent=40.0;
input bool InpEnableTP1PartialClose=true;
input bool InpEnableTP2PartialClose=true;
input bool InpEnableTPMilestoneNotifications=true;
input bool InpEnableStopNotifications=true;
input bool InpExitOnOppositeH1=true;
input ulong InpMagicNumber=26012801;
input int InpDeviationPoints=20;

input group "Market and scanning"
input bool InpEnableSessionFilter=false;
input int InpSessionStartHour=0;
input int InpSessionEndHour=23;
input bool InpAutomaticMarketDiscovery=true;
input bool InpEnableMultiSymbolScanning=true;
input bool InpScanMarketWatchOnly=false;
input bool InpEnableForex=true;
input bool InpEnableMetals=true;
input bool InpEnableCommodities=true;
input bool InpEnableIndices=true;
input bool InpEnableCryptocurrencies=true;
input bool InpEnableSyntheticIndices=true;
input bool InpEnableOtherCFDs=true;
input int InpSymbolsPerTimer=8;
input int InpDashboardMaximumRows=15;
input int InpMaximumDailyTrades=10;
input double InpMaximumAccountRiskPercent=2.0;
input double InpMaximumCorrelatedRiskPercent=1.0;
input int InpMaximumCorrelatedPositions=2;
input int InpTimerSeconds=2;
input bool InpShowDashboard=false;
input bool InpShowScannerDashboard=false;
input bool InpDrawSignals=true;
input bool InpRunBasicSanityChecksOnInit=false;

CTrade g_trade;
string g_last_reason="Waiting for a new closed M1 candle";
string g_last_buy="None";
string g_last_sell="None";
int g_last_signal_strength=0;
string g_prefix="SGFX_";
ScannerRow g_scanner_rows[];
SpikeMonitor g_spike_monitors[];
int g_dashboard_symbol_rows[];
TradeCandidate g_pending_candidates[];
TradeExecution g_latest_execution;
string g_latest_signal_description="No confirmed signal";
string g_latest_signal_symbol="";
ENUM_SIGNAL_STRATEGY g_latest_signal_strategy=SIGNAL_STRATEGY_NONE;
ENUM_BELLY_DIRECTION g_latest_signal_direction=BELLY_NONE;
double g_latest_signal_price=0.0;
datetime g_latest_signal_time=0;
int g_scan_cursor=0;
bool g_scan_running=false;
datetime g_last_scan_time=0;
int g_last_scanned_count=0;
int g_potential_spike_count=0;
int g_confirmed_entry_count=0;

long SymbolHash(const string symbol);
void RestoreExecutionHistoryMarkers(const string symbol);
void RestoreSpikePredictionMarkers(const string symbol);
void ScanAdditionalTimeframes(const string symbol,TradeCandidate &candidates[]);
void SetSpikeState(const string symbol,const ENUM_TIMEFRAMES timeframe,
                   const ENUM_SPIKE_STATE state,const ENUM_BELLY_DIRECTION direction,
                   const int score,const datetime bar_time);
string StrategyName(const ENUM_SIGNAL_STRATEGY strategy);
string SpikeStateName(const ENUM_SPIKE_STATE state);
bool DrawRegularSignalArrow(const string symbol,const ENUM_TIMEFRAMES timeframe,
                            const BellySignal &signal,const int score,
                            const double price);
bool DrawReversalArrow(const long chart,const string symbol,const BellySignal &signal,
                       const double price);
bool SignalSpacingAllows(const string symbol,const datetime signal_time);
bool PredictiveSpikeEntryAllowed(const string symbol,const ENUM_TIMEFRAMES timeframe);
bool ApplyCleanChart(const long chart,const string symbol);
void ScanHistoricalChart(const long chart,const string symbol);
bool ScanLiveTrendSignal(const long chart,const string symbol,BellySignal &signal,
                         int &score);
void DrawChartAnalysis(const long chart,const string symbol);
ENUM_BELLY_DIRECTION MarketStructureBiasAt(const MqlRates &rates[],const int count,
                                           const int signal_shift);
bool SameCandidate(const TradeCandidate &left,const TradeCandidate &right);

// Pattern definitions use closed candles. Crosses are dojis contained in the
// previous real body; the prior candle sets bias. The retest hammer is a
// bearish shooting-star rejection at supply.
double CandleBody(const MqlRates &bar) { return MathAbs(bar.close-bar.open); }
double CandleRange(const MqlRates &bar) { return bar.high-bar.low; }
bool Bull(const MqlRates &bar) { return bar.close>bar.open; }
bool Bear(const MqlRates &bar) { return bar.close<bar.open; }
bool Doji(const MqlRates &bar)
  {
   double range=CandleRange(bar);
   return range>0.0 && CandleBody(bar)<=range*InpDojiBodyPercent/100.0;
  }

string InitialRiskKey(const ulong position_id)
  {
   return "SGFX_RISK_"+IntegerToString((long)AccountInfoInteger(ACCOUNT_LOGIN))+"_"+
          IntegerToString((long)position_id);
  }

string PositionTargetKey(const ulong position_id,const string suffix)
  {
   return "SGFX_"+suffix+"_"+IntegerToString((long)AccountInfoInteger(ACCOUNT_LOGIN))+"_"+
          IntegerToString((long)position_id);
  }

ENUM_TRADE_STYLE TradeStyleForSignal(const BellySignal &signal)
  {
   if(signal.strength>=InpHoldStrengthMinimum) return TRADE_STYLE_HOLD;
   if(signal.strategy!=SIGNAL_STRATEGY_BELLY ||
      signal.strength<=InpScalpStrengthMaximum) return TRADE_STYLE_SCALP;
   return TRADE_STYLE_INTRADAY;
  }

string TradeStyleName(const ENUM_TRADE_STYLE style)
  {
   if(style==TRADE_STYLE_SCALP) return "SCALP";
   if(style==TRADE_STYLE_HOLD) return "HOLD";
   return "INTRADAY";
  }

void SendTradeEventNotification(const string event_id,const string subject,const string body,
                                const bool milestone=false)
  {
   string key="SGFX_EVENT_"+IntegerToString((long)AccountInfoInteger(ACCOUNT_LOGIN))+"_"+
              IntegerToString((long)InpMagicNumber)+"_"+IntegerToString(SymbolHash(event_id));
   if(GlobalVariableCheck(key)) return;
   GlobalVariableSet(key,(double)TimeCurrent());
   if(milestone && !InpEnableTPMilestoneNotifications) return;
   Alert(subject+"\n"+body);
   if(InpEnableTradeSound && !PlaySound(InpTradeSoundFile))
      Print("Trade sound could not be played: ",InpTradeSoundFile);
   if(InpEnablePushNotifications && !SendNotification(subject+"\n"+body))
      Print("Push notification failed for event ",event_id," error ",GetLastError());
   if(InpEnableEmailNotifications && !SendMail(subject,body))
      Print("Email notification failed for event ",event_id," error ",GetLastError());
  }

string PatternName(const ENUM_BELLY_PATTERN pattern)
  {
   switch(pattern)
     {
      case PATTERN_BULL_HARAMI: return "Bull Harami";
      case PATTERN_BULL_CROSS: return "Bull Cross";
      case PATTERN_BULL_ENGULFING: return "Bullish Engulfing";
      case PATTERN_BULL_PIERCING: return "Bullish Piercing";
      case PATTERN_MORNING_STAR: return "Morning Star";
      case PATTERN_DARK_CLOUD: return "Dark Cloud";
      case PATTERN_BEAR_CROSS: return "Bear Cross";
      case PATTERN_BEAR_ENGULFING: return "Bearish Engulfing";
      case PATTERN_BEAR_HARAMI: return "Bear Harami";
      case PATTERN_HAMMER_AFTER_RETEST: return "Hammer After Retest";
      default: return "None";
     }
  }

ENUM_BELLY_DIRECTION PatternDirection(const ENUM_BELLY_PATTERN pattern)
  {
   if(pattern>=PATTERN_BULL_HARAMI && pattern<=PATTERN_MORNING_STAR)
      return BELLY_BUY;
   if(pattern>=PATTERN_DARK_CLOUD && pattern<=PATTERN_HAMMER_AFTER_RETEST)
      return BELLY_SELL;
   return BELLY_NONE;
  }

double MeanTrueRange(const MqlRates &rates[],const int start,const int count)
  {
   if(count<1) return 0.0;
   double total=0.0;
   int used=0;
   for(int i=start;i<start+count;i++)
     {
      double previous_close=rates[i+1].close;
      double tr=MathMax(rates[i].high-rates[i].low,
                        MathMax(MathAbs(rates[i].high-previous_close),
                                MathAbs(rates[i].low-previous_close)));
      if(tr>0.0) { total+=tr; used++; }
     }
   return used>0 ? total/used : 0.0;
  }

bool IsPivot(const MqlRates &rates[],const int count,const int shift,const int radius,const bool high_pivot)
  {
   if(shift-radius<2 || shift+radius>=count) return false;
   for(int k=1;k<=radius;k++)
     {
      if(high_pivot && (rates[shift].high<=rates[shift-k].high ||
                        rates[shift].high<rates[shift+k].high)) return false;
      if(!high_pivot && (rates[shift].low>=rates[shift-k].low ||
                         rates[shift].low>rates[shift+k].low)) return false;
     }
   return true;
  }

ENUM_BELLY_DIRECTION MarketStructureBias(const MqlRates &rates[],const int count)
  {
   int radius=MathMax(1,InpPivotLeftRight);
   int lookback=MathMin(count-radius-1,MathMax(40,InpZoneLookbackBars));
   int recent_high=-1,previous_high=-1,recent_low=-1,previous_low=-1;
   for(int shift=radius+2;shift<lookback;shift++)
     {
      if(recent_high<0 && IsPivot(rates,count,shift,radius,true))
         recent_high=shift;
      else if(recent_high>=0 && previous_high<0 &&
              IsPivot(rates,count,shift,radius,true))
         previous_high=shift;
      if(recent_low<0 && IsPivot(rates,count,shift,radius,false))
         recent_low=shift;
      else if(recent_low>=0 && previous_low<0 &&
              IsPivot(rates,count,shift,radius,false))
         previous_low=shift;
      if(previous_high>=0 && previous_low>=0) break;
     }
   if(recent_high<0 || previous_high<0 || recent_low<0 || previous_low<0)
      return BELLY_NONE;
   bool higher_high=rates[recent_high].high>rates[previous_high].high;
   bool higher_low=rates[recent_low].low>rates[previous_low].low;
   bool lower_high=rates[recent_high].high<rates[previous_high].high;
   bool lower_low=rates[recent_low].low<rates[previous_low].low;
   if(higher_high && higher_low) return BELLY_BUY;
   if(lower_high && lower_low) return BELLY_SELL;
   if(rates[1].close>rates[previous_high].high) return BELLY_BUY;
   if(rates[1].close<rates[previous_low].low) return BELLY_SELL;
   return BELLY_NONE;
  }

ENUM_BELLY_DIRECTION ImbalanceDirection(const MqlRates &rates[],const int count)
  {
   if(count<4) return BELLY_NONE;
   if(rates[1].low>rates[3].high) return BELLY_BUY;
   if(rates[1].high<rates[3].low) return BELLY_SELL;
   return BELLY_NONE;
  }

bool ZoneWasRetested(const MqlRates &rates[],const int pivot_shift,const double low,
                     const double high,const bool supply)
  {
   for(int i=pivot_shift-1;i>=1;i--)
     {
      if(rates[i].low<=high && rates[i].high>=low)
         return true;
      if(supply && rates[i].close>high) return false;
      if(!supply && rates[i].close<low) return false;
     }
   return false;
  }

void AddZone(BellyZone &zones[],const BellyZone &candidate,const int max_each)
  {
   int side_count=0;
   for(int i=0;i<ArraySize(zones);i++)
     {
      if(zones[i].supply!=candidate.supply) continue;
      side_count++;
      double overlap=MathMin(zones[i].upper,candidate.upper)-MathMax(zones[i].lower,candidate.lower);
      if(overlap>0.0)
        {
         if(candidate.strength>zones[i].strength) zones[i]=candidate;
         return;
        }
     }
   if(side_count<max_each)
     {
      int n=ArraySize(zones);
      ArrayResize(zones,n+1);
      zones[n]=candidate;
     }
  }

void BuildZones(const MqlRates &rates[],const int count,BellyZone &zones[])
  {
   ArrayResize(zones,0);
   if(!InpEnableSupplyDemand || count<30) return;
   int last=MathMin(InpZoneLookbackBars,count-InpPivotLeftRight-2);
   int radius=MathMax(1,InpPivotLeftRight);
   for(int shift=radius+2;shift<=last;shift++)
     {
      if(shift>InpZoneMaxAgeBars) continue;
      double atr=MeanTrueRange(rates,shift,MathMin(14,count-shift-2));
      if(atr<=0.0) continue;
      for(int side=0;side<2;side++)
        {
         bool supply=(side==0);
         if(!IsPivot(rates,count,shift,radius,supply)) continue;
         double candle_body_top=MathMax(rates[shift].open,rates[shift].close);
         double candle_body_bottom=MathMin(rates[shift].open,rates[shift].close);
         double lower=supply ? candle_body_top : rates[shift].low;
         double upper=supply ? rates[shift].high : candle_body_bottom;
         if(upper<=lower || upper-lower>atr*InpZoneMaxWidthATR) continue;
         int impulse_shift=-1;
         for(int j=shift-1;j>=MathMax(1,shift-InpDisplacementBars);j--)
           {
            if(supply && Bear(rates[j]) && rates[shift].high-rates[j].close>=atr*InpDisplacementATR)
              { impulse_shift=j; break; }
            if(!supply && Bull(rates[j]) && rates[j].close-rates[shift].low>=atr*InpDisplacementATR)
              { impulse_shift=j; break; }
           }
         if(impulse_shift<0) continue;
         bool invalid=false;
         int reactions=0;
         for(int j=shift-1;j>=1;j--)
           {
            if(supply && rates[j].close>upper) { invalid=true; break; }
            if(!supply && rates[j].close<lower) { invalid=true; break; }
            if(rates[j].low<=upper && rates[j].high>=lower) reactions++;
           }
         if(invalid) continue;
         BellyZone zone;
         zone.supply=supply;
         zone.lower=lower;
         zone.upper=upper;
         zone.origin=rates[shift].time;
         zone.fresh=!ZoneWasRetested(rates,shift,lower,upper,supply);
         zone.active=true;
         zone.strength=1+(int)MathMin(3.0,(rates[impulse_shift].high-rates[impulse_shift].low)/atr)+
                       (zone.fresh ? 1 : 0)+(reactions>0 ? 1 : 0);
         if(zone.strength<InpMinimumZoneStrength) continue;
         AddZone(zones,zone,MathMax(1,InpMaximumZonesPerSide));
        }
     }
  }

bool SignalTouchesZone(const MqlRates &signal,const BellyZone &zone)
  {
   return signal.low<=zone.upper && signal.high>=zone.lower;
  }

int FindSignalZone(const MqlRates &signal,const BellyZone &zones[],const bool supply)
  {
   int best=-1;
   double nearest=DBL_MAX;
   for(int i=0;i<ArraySize(zones);i++)
     {
      if(zones[i].supply!=supply || !zones[i].active) continue;
      if(InpRequireFreshZone && !zones[i].fresh) continue;
      if(!SignalTouchesZone(signal,zones[i])) continue;
      double center=(zones[i].lower+zones[i].upper)*0.5;
      double dist=MathAbs(signal.close-center);
      if(dist<nearest) { nearest=dist; best=i; }
     }
   return best;
  }

bool ThreeCandlePattern(const MqlRates &oldest,const MqlRates &middle,const MqlRates &latest,
                        const ENUM_BELLY_PATTERN pattern)
  {
   double old_body=CandleBody(oldest), mid_body=CandleBody(middle), new_body=CandleBody(latest);
   if(pattern==PATTERN_MORNING_STAR)
      return Bear(oldest) && old_body>CandleRange(oldest)*0.45 &&
             mid_body<=old_body*0.65 && Bull(latest) &&
             latest.close>(oldest.open+oldest.close)*0.5;
   if(pattern==PATTERN_DARK_CLOUD)
      return Bull(oldest) && Bear(latest) && new_body>0.0 &&
             latest.open>=oldest.close-old_body*InpPiercingTolerancePercent/100.0 &&
             latest.close<(oldest.open+oldest.close)*0.5 && latest.close>oldest.open;
   return false;
  }

ENUM_BELLY_PATTERN DetectCandlePattern(const MqlRates &rates[],const int count,const bool supply_touched,
                                       const double point)
  {
   if(count<5) return PATTERN_NONE;
   const MqlRates latest=rates[1];
   const MqlRates previous=rates[2];
   const MqlRates oldest=rates[3];
   double old_body=CandleBody(previous), body=CandleBody(latest);
   double tolerance=InpEngulfTolerancePoints*point;
   if(InpBullEngulfing && Bear(previous) && Bull(latest) &&
      latest.open<=previous.close+tolerance && latest.close>=previous.open-tolerance)
      return PATTERN_BULL_ENGULFING;
   if(InpBearEngulfing && Bull(previous) && Bear(latest) &&
      latest.open>=previous.close-tolerance && latest.close<=previous.open+tolerance)
      return PATTERN_BEAR_ENGULFING;
   if(InpBullCross && Bear(previous) && Doji(latest) &&
      latest.high<=previous.open+tolerance && latest.low>=previous.close-tolerance)
      return PATTERN_BULL_CROSS;
   if(InpBearCross && Bull(previous) && Doji(latest) &&
      latest.high<=previous.close+tolerance && latest.low>=previous.open-tolerance)
      return PATTERN_BEAR_CROSS;
   if(InpBullHarami && Bear(previous) && Bull(latest) && body<old_body &&
      latest.open>=previous.close-tolerance && latest.close<=previous.open+tolerance)
      return PATTERN_BULL_HARAMI;
   if(InpBearHarami && Bull(previous) && Bear(latest) && body<old_body &&
      latest.open<=previous.close+tolerance && latest.close>=previous.open-tolerance)
      return PATTERN_BEAR_HARAMI;
   if(InpBullPiercing && Bear(previous) && Bull(latest) && old_body>0.0 &&
      latest.open<=previous.close+old_body*InpPiercingTolerancePercent/100.0 &&
      latest.close>(previous.open+previous.close)*0.5 && latest.close<previous.open)
      return PATTERN_BULL_PIERCING;
   if(InpMorningStar && ThreeCandlePattern(oldest,previous,latest,PATTERN_MORNING_STAR))
      return PATTERN_MORNING_STAR;
   if(InpDarkCloud && ThreeCandlePattern(oldest,previous,latest,PATTERN_DARK_CLOUD))
      return PATTERN_DARK_CLOUD;
   if(InpHammerAfterRetest && supply_touched && body>0.0)
     {
      double lower_wick=MathMin(latest.open,latest.close)-latest.low;
      double upper_wick=latest.high-MathMax(latest.open,latest.close);
      if(upper_wick>=2.0*body && lower_wick<=body*0.5)
         return PATTERN_HAMMER_AFTER_RETEST;
     }
   return PATTERN_NONE;
  }

string UpperText(string value)
  {
   StringToUpper(value);
   return value;
  }

bool HasToken(const string text,const string token)
  {
   return StringFind(UpperText(text),token)>=0;
  }

bool IsForexSymbol(const string symbol)
  {
   long mode=SymbolInfoInteger(symbol,SYMBOL_TRADE_CALC_MODE);
   string path=SymbolInfoString(symbol,SYMBOL_PATH);
   return mode==SYMBOL_CALC_MODE_FOREX ||
          mode==SYMBOL_CALC_MODE_FOREX_NO_LEVERAGE ||
          HasToken(path,"FOREX") || HasToken(path,"CURRENCY");
  }

bool SymbolCategoryEnabled(const string symbol)
  {
   string path=SymbolInfoString(symbol,SYMBOL_PATH);
   string name=UpperText(symbol+" "+path);
   if(IsForexSymbol(symbol)) return InpEnableForex;
   if(HasToken(name,"SYNTHETIC") || HasToken(name,"VOLATILITY INDEX") ||
      HasToken(name,"VOLATILITY") || HasToken(name,"BOOM") || HasToken(name,"CRASH") ||
      HasToken(name,"STEP") || HasToken(name,"JUMP") ||
      HasToken(name,"RANGE BREAK") || HasToken(name," DEX") ||
      StringFind(name,"DEX ")==0 ||
      HasToken(name,"DRIFT") || HasToken(name,"HYBRID") ||
      HasToken(name,"PAIN") || HasToken(name,"GAIN"))
      return InpEnableSyntheticIndices;
   if(HasToken(name,"CRYPTO") || HasToken(name,"BITCOIN") || HasToken(name,"ETHEREUM") ||
      HasToken(name,"BTC") || HasToken(name,"ETH") || HasToken(name,"LITECOIN") ||
      HasToken(name,"LTC") || HasToken(name,"XRP") || HasToken(name,"DOGE") ||
      HasToken(name,"ADA") || HasToken(name,"SOL") || HasToken(name,"BNB"))
      return InpEnableCryptocurrencies;
   if(HasToken(name,"METAL") || HasToken(name,"GOLD") || HasToken(name,"SILVER") ||
      HasToken(name,"PLATINUM") || HasToken(name,"PALLADIUM") ||
      HasToken(name,"XAU") || HasToken(name,"XAG") || HasToken(name,"XPT") || HasToken(name,"XPD"))
      return InpEnableMetals;
   if(HasToken(name,"INDEX") || HasToken(name,"INDICES") || HasToken(name,"US30") ||
      HasToken(name,"US500") || HasToken(name,"US100") || HasToken(name,"US2000") ||
      HasToken(name,"NAS100") || HasToken(name,"SPX") || HasToken(name,"DAX") ||
      HasToken(name,"GER40") || HasToken(name,"FRA40") || HasToken(name,"UK100") ||
      HasToken(name,"JP225") || HasToken(name,"HK50") || HasToken(name,"AUS200"))
      return InpEnableIndices;
   if(HasToken(name,"COMMODIT") || HasToken(name,"OIL") || HasToken(name,"BRENT") ||
      HasToken(name,"WTI") || HasToken(name,"GAS") || HasToken(name,"COFFEE") ||
      HasToken(name,"CORN") || HasToken(name,"WHEAT"))
      return InpEnableCommodities;
   long calc_mode=SymbolInfoInteger(symbol,SYMBOL_TRADE_CALC_MODE);
   if(calc_mode==SYMBOL_CALC_MODE_FUTURES || calc_mode==SYMBOL_CALC_MODE_EXCH_STOCKS ||
      calc_mode==SYMBOL_CALC_MODE_EXCH_FUTURES ||
      calc_mode==SYMBOL_CALC_MODE_CFD || calc_mode==SYMBOL_CALC_MODE_CFDINDEX ||
      calc_mode==SYMBOL_CALC_MODE_CFDLEVERAGE)
      return InpEnableOtherCFDs;
   return false;
  }

bool IsEligibleSymbol(const string symbol,const bool select_for_scanning)
  {
   if(symbol=="") return false;
   if(!SymbolCategoryEnabled(symbol)) return false;
   long mode=SymbolInfoInteger(symbol,SYMBOL_TRADE_MODE);
   if(mode==SYMBOL_TRADE_MODE_DISABLED || mode==SYMBOL_TRADE_MODE_CLOSEONLY) return false;
   if(select_for_scanning && !SymbolSelect(symbol,true)) return false;
   return true;
  }

int FindScannerRow(const string symbol)
  {
   for(int i=0;i<ArraySize(g_scanner_rows);i++)
      if(g_scanner_rows[i].symbol==symbol) return i;
   return -1;
  }

int EnsureScannerRow(const string symbol)
  {
   int index=FindScannerRow(symbol);
   if(index>=0) return index;
   index=ArraySize(g_scanner_rows);
   ArrayResize(g_scanner_rows,index+1);
   g_scanner_rows[index].symbol=symbol;
   g_scanner_rows[index].bar_time=0;
   g_scanner_rows[index].h1_text="Loading";
   g_scanner_rows[index].m15_text="Loading";
   g_scanner_rows[index].signal_text="None";
   g_scanner_rows[index].strategy_text="None";
   g_scanner_rows[index].zone_text="None";
   g_scanner_rows[index].status="SCANNING";
   g_scanner_rows[index].spike_text="NORMAL";
   g_scanner_rows[index].reason="Initial scan pending";
   g_scanner_rows[index].signal_time=0;
   g_scanner_rows[index].signal_timeframe=InpEntryTimeframe;
   g_scanner_rows[index].score=0;
   g_scanner_rows[index].direction=BELLY_NONE;
   g_scanner_rows[index].execution_order=0;
   g_scanner_rows[index].execution_deal=0;
   g_scanner_rows[index].execution_position=0;
   g_scanner_rows[index].execution_price=0.0;
   g_scanner_rows[index].execution_stop=0.0;
   g_scanner_rows[index].execution_target=0.0;
   g_scanner_rows[index].execution_target1=0.0;
   g_scanner_rows[index].execution_target2=0.0;
   g_scanner_rows[index].execution_volume=0.0;
   g_scanner_rows[index].execution_time=0;
   return index;
  }

bool LoadRates(const string symbol,const ENUM_TIMEFRAMES timeframe,const int requested,
               MqlRates &rates[],const int start_shift=0)
  {
   ArraySetAsSeries(rates,true);
   int copied=CopyRates(symbol,timeframe,start_shift,requested,rates);
   return copied>=MathMin(40,requested);
  }

bool GetSignal(const string symbol,const ENUM_TIMEFRAMES timeframe,BellySignal &signal,
               BellyZone &zones[],MqlRates &rates[],const int signal_bar_shift=1)
  {
   signal.direction=BELLY_NONE;
   signal.pattern=PATTERN_NONE;
   signal.bar_time=0;
   signal.strength=0;
   signal.zone_index=-1;
   signal.strategy=SIGNAL_STRATEGY_BELLY;
   int requested=MathMax(InpZoneLookbackBars+InpPivotLeftRight+20,80);
   if(signal_bar_shift<1 ||
      !LoadRates(symbol,timeframe,requested,rates,signal_bar_shift-1)) return false;
   BuildZones(rates,ArraySize(rates),zones);
   int buy_zone=FindSignalZone(rates[1],zones,false);
   int sell_zone=FindSignalZone(rates[1],zones,true);
   bool supply_touched=(sell_zone>=0);
   double point=SymbolInfoDouble(symbol,SYMBOL_POINT);
   ENUM_BELLY_PATTERN pattern=DetectCandlePattern(rates,ArraySize(rates),supply_touched,point);
   if(pattern==PATTERN_NONE) return true;
   ENUM_BELLY_DIRECTION direction=PatternDirection(pattern);
   int zone_index=direction==BELLY_BUY ? buy_zone : sell_zone;
   if(zone_index<0) return true;
   signal.direction=direction;
   signal.pattern=pattern;
   signal.bar_time=rates[1].time;
   signal.strength=zones[zone_index].strength+(pattern==PATTERN_BULL_CROSS ||
                  pattern==PATTERN_BULL_PIERCING || pattern==PATTERN_DARK_CLOUD ||
                  pattern==PATTERN_BEAR_CROSS ? 1 : 0);
   signal.zone_index=zone_index;
   signal.strategy=SIGNAL_STRATEGY_BELLY;
   return true;
  }

bool SpikeCandle(const MqlRates &bars[],const int count,const int shift,const double atr)
  {
   if(shift<1 || shift+12>=count || atr<=0.0) return false;
   double range=CandleRange(bars[shift]);
   double range_factor=InpSignalSensitivity==SIGNAL_SENSITIVITY_CONSERVATIVE?1.0:
                       (InpSignalSensitivity==SIGNAL_SENSITIVITY_AGGRESSIVE?0.70:0.85);
   double history_factor=InpSignalSensitivity==SIGNAL_SENSITIVITY_CONSERVATIVE?1.0:
                         (InpSignalSensitivity==SIGNAL_SENSITIVITY_AGGRESSIVE?0.70:0.85);
   double shape_factor=InpSignalSensitivity==SIGNAL_SENSITIVITY_CONSERVATIVE?1.0:
                       (InpSignalSensitivity==SIGNAL_SENSITIVITY_AGGRESSIVE?0.80:0.90);
   if(range<atr*InpSpikeRangeATR*range_factor) return false;
   double historical=0.0;
   for(int i=shift+1;i<=shift+10;i++) historical+=CandleRange(bars[i]);
   historical/=10.0;
   if(historical<=0.0 || range<historical*InpSpikeHistoryRangeMultiplier*history_factor)
      return false;
   double body_ratio=CandleBody(bars[shift])/range;
   double wick_ratio=(range-CandleBody(bars[shift]))/range;
   return body_ratio*100.0>=InpSpikeBodyRangePercent*shape_factor ||
          wick_ratio*100.0>=InpSpikeWickRangePercent*shape_factor;
  }

bool DetectSpikeSignal(const MqlRates &bars[],const int count,BellySignal &signal)
  {
   signal.direction=BELLY_NONE;
   signal.pattern=PATTERN_NONE;
   signal.bar_time=0;
   signal.strength=0;
   signal.zone_index=-1;
   signal.strategy=SIGNAL_STRATEGY_SPIKE;
   if(count<20) return false;
   double atr=MeanTrueRange(bars,3,14);
   if(atr<=0.0 || !SpikeCandle(bars,count,2,atr)) return false;
   MqlRates spike=bars[2],confirm=bars[1];
   if(Bull(spike) && Bull(confirm) && confirm.close>=(spike.open+spike.close)*0.5)
      signal.direction=BELLY_BUY;
   else if(Bear(spike) && Bear(confirm) && confirm.close<=(spike.open+spike.close)*0.5)
      signal.direction=BELLY_SELL;
   else return true;
   signal.bar_time=confirm.time;
   signal.strength=2+(int)MathMin(5.0,CandleRange(spike)/atr);
   return true;
  }

bool DetectAntiSpikeSignal(const MqlRates &bars[],const int count,BellySignal &signal)
  {
   signal.direction=BELLY_NONE;
   signal.pattern=PATTERN_NONE;
   signal.bar_time=0;
   signal.strength=0;
   signal.zone_index=-1;
   signal.strategy=SIGNAL_STRATEGY_ANTI_SPIKE;
   if(count<20) return false;
   double atr=MeanTrueRange(bars,3,14);
   if(atr<=0.0 || !SpikeCandle(bars,count,2,atr)) return false;
   MqlRates spike=bars[2],reversal=bars[1];
   double body=CandleBody(reversal);
   if(body<=0.0 || reversal.close<spike.low || reversal.close>spike.high) return true;
   double upper_wick=reversal.high-MathMax(reversal.open,reversal.close);
   double lower_wick=MathMin(reversal.open,reversal.close)-reversal.low;
   if(Bull(spike) && Bear(reversal) && reversal.close<(spike.open+spike.close)*0.5 &&
      (upper_wick>=body*InpAntiSpikeWickRatio || reversal.close<spike.open))
      signal.direction=BELLY_SELL;
   else if(Bear(spike) && Bull(reversal) && reversal.close>(spike.open+spike.close)*0.5 &&
           (lower_wick>=body*InpAntiSpikeWickRatio || reversal.close>spike.open))
      signal.direction=BELLY_BUY;
   if(signal.direction!=BELLY_NONE)
     {
      signal.bar_time=reversal.time;
      signal.strength=2+(int)MathMin(5.0,CandleRange(spike)/atr);
     }
   return true;
  }

bool StrategyModeAllows(const ENUM_SIGNAL_STRATEGY strategy)
  {
   if(strategy==SIGNAL_STRATEGY_BELLY)
      return InpEnableBellyStrategy &&
             (InpStrategyMode==STRATEGY_BELLY_ONLY || InpStrategyMode==STRATEGY_BELLY_SPIKE ||
              InpStrategyMode==STRATEGY_BELLY_ANTI_SPIKE || InpStrategyMode==STRATEGY_ALL);
   if(strategy==SIGNAL_STRATEGY_SPIKE)
      return InpEnableSpikeStrategy &&
             (InpStrategyMode==STRATEGY_SPIKE_ONLY || InpStrategyMode==STRATEGY_BELLY_SPIKE ||
              InpStrategyMode==STRATEGY_SPIKE_ANTI_SPIKE || InpStrategyMode==STRATEGY_ALL);
   if(strategy==SIGNAL_STRATEGY_ANTI_SPIKE)
      return InpEnableAntiSpikeStrategy &&
             (InpStrategyMode==STRATEGY_ANTI_SPIKE_ONLY ||
              InpStrategyMode==STRATEGY_BELLY_ANTI_SPIKE ||
              InpStrategyMode==STRATEGY_SPIKE_ANTI_SPIKE || InpStrategyMode==STRATEGY_ALL);
   return false;
  }

string StrategyName(const ENUM_SIGNAL_STRATEGY strategy)
  {
   if(strategy==SIGNAL_STRATEGY_BELLY) return "Belly";
   if(strategy==SIGNAL_STRATEGY_SPIKE) return "Spike";
   if(strategy==SIGNAL_STRATEGY_ANTI_SPIKE) return "Anti-Spike";
   return "None";
  }

string SignalName(const BellySignal &signal)
  {
   if(signal.strategy==SIGNAL_STRATEGY_BELLY && signal.pattern==PATTERN_NONE)
      return "Strong trend continuation";
   if(signal.strategy==SIGNAL_STRATEGY_SPIKE)
      return signal.direction==BELLY_BUY?"Spike continuation BUY":"Spike continuation SELL";
   if(signal.strategy==SIGNAL_STRATEGY_ANTI_SPIKE)
      return signal.direction==BELLY_BUY?"Spike reversal BUY":"Spike reversal SELL";
   return PatternName(signal.pattern);
  }

string RetcodeExplanation(const uint code)
  {
   switch(code)
     {
      case TRADE_RETCODE_INVALID_VOLUME: return "invalid volume";
      case TRADE_RETCODE_NO_MONEY: return "insufficient margin";
      case TRADE_RETCODE_INVALID_STOPS: return "invalid stops";
      case TRADE_RETCODE_MARKET_CLOSED: return "market closed";
      case TRADE_RETCODE_TRADE_DISABLED: return "trading disabled";
      case TRADE_RETCODE_REQUOTE: return "requote";
      case TRADE_RETCODE_PRICE_CHANGED: return "price changed";
      case TRADE_RETCODE_INVALID_FILL: return "unsupported filling mode";
      case TRADE_RETCODE_LIMIT_POSITIONS: return "maximum positions reached";
      case TRADE_RETCODE_PRICE_OFF: return "no current price";
      case TRADE_RETCODE_TOO_MANY_REQUESTS: return "too many trade requests";
      default: return "broker rejected or did not complete request";
     }
  }

string StatusFromReason(const string reason)
  {
   if(StringFind(reason,"Spread")>=0) return "SPREAD TOO HIGH";
   if(StringFind(reason,"permission")>=0 || StringFind(reason,"disabled")>=0 ||
      StringFind(reason,"trading mode")>=0 || StringFind(reason,"trade mode")>=0 ||
      StringFind(reason,"market closed")>=0 || StringFind(reason,"filling")>=0 ||
      StringFind(reason,"broker")>=0)
      return "TRADING DISABLED";
   if(StringFind(reason,"risk")>=0 || StringFind(reason,"limit")>=0 ||
      StringFind(reason,"position")>=0 || StringFind(reason,"margin")>=0 ||
      StringFind(reason,"volume")>=0 || StringFind(reason,"stop")>=0 ||
      StringFind(reason,"Maximum")>=0 || StringFind(reason,"Opposite")>=0)
      return "RISK LIMIT REACHED";
   return "NO TRADE";
  }

double NormalizeToTick(const string symbol,const double price)
  {
   double tick_size=SymbolInfoDouble(symbol,SYMBOL_TRADE_TICK_SIZE);
   int digits=(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS);
   if(tick_size<=0.0) return NormalizeDouble(price,digits);
   return NormalizeDouble(MathRound(price/tick_size)*tick_size,digits);
  }

double NormalizePriceDirectionally(const string symbol,const double price,const bool round_up)
  {
   double tick_size=SymbolInfoDouble(symbol,SYMBOL_TRADE_TICK_SIZE);
   int digits=(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS);
   if(tick_size<=0.0) return NormalizeDouble(price,digits);
   double units=price/tick_size;
   double rounded=round_up?MathCeil(units-1e-10):MathFloor(units+1e-10);
   return NormalizeDouble(rounded*tick_size,digits);
  }

double NormalizeVolume(const string symbol,double volume)
  {
   double minimum=SymbolInfoDouble(symbol,SYMBOL_VOLUME_MIN);
   double maximum=SymbolInfoDouble(symbol,SYMBOL_VOLUME_MAX);
   double step=SymbolInfoDouble(symbol,SYMBOL_VOLUME_STEP);
   if(step<=0.0 || minimum<=0.0 || maximum<minimum) return 0.0;
   volume=MathMin(maximum,MathFloor(volume/step+1e-9)*step);
   if(volume<minimum) return 0.0;
   int digits=0;
   while(digits<8 && MathAbs(step-NormalizeDouble(step,digits))>1e-10) digits++;
   return NormalizeDouble(volume,digits);
  }

double StrategyRiskPercent(const ENUM_SIGNAL_STRATEGY strategy)
  {
   double requested=InpRiskPercent;
   if(strategy==SIGNAL_STRATEGY_BELLY) requested=InpBellyRiskPercent;
   if(strategy==SIGNAL_STRATEGY_SPIKE) requested=InpSpikeRiskPercent;
   if(strategy==SIGNAL_STRATEGY_ANTI_SPIKE) requested=InpAntiSpikeRiskPercent;
   double cap=InpRiskMode==BELLY_RISK_CONSERVATIVE?0.5:
              (InpRiskMode==BELLY_RISK_BALANCED?1.0:2.0);
   return MathMin(requested,cap);
  }

double EffectiveRiskPercent(const ENUM_SIGNAL_STRATEGY strategy)
  {
   double cap=InpRiskMode==BELLY_RISK_CONSERVATIVE?0.5:
              (InpRiskMode==BELLY_RISK_BALANCED?1.0:2.0);
   return MathMin(StrategyRiskPercent(strategy),cap);
  }

double CalculateVolume(const string symbol,const ENUM_BELLY_DIRECTION direction,
                       const double entry,const double stop,const ENUM_SIGNAL_STRATEGY strategy,
                       string &reason)
  {
   if(InpUseFixedLot)
     {
      double fixed=NormalizeVolume(symbol,InpFixedLot);
      if(fixed<=0.0) reason="Fixed lot is incompatible with broker volume minimum/step";
      else reason="Fixed volume accepted";
      return fixed;
     }
   double risk_money=AccountInfoDouble(ACCOUNT_EQUITY)*EffectiveRiskPercent(strategy)/100.0;
   double loss=0.0;
   ENUM_ORDER_TYPE type=direction==BELLY_BUY ? ORDER_TYPE_BUY : ORDER_TYPE_SELL;
   ResetLastError();
   if(!OrderCalcProfit(type,symbol,1.0,entry,stop,loss))
     {
      reason=StringFormat("OrderCalcProfit failed (%d)",GetLastError());
      return 0.0;
     }
   loss=MathAbs(loss);
   if(loss<=0.0) { reason="Calculated stop-loss risk is zero"; return 0.0; }
   double volume=NormalizeVolume(symbol,risk_money/loss);
   if(volume<=0.0) reason="Risk-based volume is below broker minimum or incompatible with volume step";
   else reason="Risk-based volume accepted";
   return volume;
  }

int CountOurPositions(const string symbol="")
  {
   int total=0;
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0) continue;
      if((ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      if(symbol!="" && PositionGetString(POSITION_SYMBOL)!=symbol) continue;
      total++;
     }
   return total;
  }

bool InSession()
  {
   if(!InpEnableSessionFilter) return true;
   MqlDateTime now;
   TimeToStruct(TimeCurrent(),now);
   if(InpSessionStartHour==InpSessionEndHour) return true;
   if(InpSessionStartHour<InpSessionEndHour)
      return now.hour>=InpSessionStartHour && now.hour<InpSessionEndHour;
   return now.hour>=InpSessionStartHour || now.hour<InpSessionEndHour;
  }

bool TradeRequestSucceeded()
  {
   uint code=g_trade.ResultRetcode();
   return code==TRADE_RETCODE_DONE || code==TRADE_RETCODE_DONE_PARTIAL;
  }

bool SetSymbolFilling(const string symbol)
  {
   if(g_trade.SetTypeFillingBySymbol(symbol)) return true;
   long modes=SymbolInfoInteger(symbol,SYMBOL_FILLING_MODE);
   if((modes & SYMBOL_FILLING_FOK)==SYMBOL_FILLING_FOK)
     {
      g_trade.SetTypeFilling(ORDER_FILLING_FOK);
      return true;
     }
   if((modes & SYMBOL_FILLING_IOC)==SYMBOL_FILLING_IOC)
     {
      g_trade.SetTypeFilling(ORDER_FILLING_IOC);
      return true;
     }
   ENUM_SYMBOL_TRADE_EXECUTION execution=(ENUM_SYMBOL_TRADE_EXECUTION)
                                          SymbolInfoInteger(symbol,SYMBOL_TRADE_EXEMODE);
   if(execution!=SYMBOL_TRADE_EXECUTION_MARKET)
     {
      g_trade.SetTypeFilling(ORDER_FILLING_RETURN);
      return true;
     }
   return false;
  }

bool TodayStats(double &realized,double &floating)
  {
   realized=0.0;
   floating=0.0;
   MqlDateTime now;
   TimeToStruct(TimeCurrent(),now);
   now.hour=0; now.min=0; now.sec=0;
   datetime midnight=StructToTime(now);
   bool history_loaded=HistorySelect(midnight,TimeCurrent());
   if(history_loaded)
     {
      for(int i=0;i<HistoryDealsTotal();i++)
        {
         ulong deal=HistoryDealGetTicket(i);
         if(deal==0) continue;
         realized+=HistoryDealGetDouble(deal,DEAL_PROFIT)+
                   HistoryDealGetDouble(deal,DEAL_COMMISSION)+
                   HistoryDealGetDouble(deal,DEAL_SWAP);
        }
     }
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0) continue;
      floating+=PositionGetDouble(POSITION_PROFIT)+PositionGetDouble(POSITION_SWAP);
     }
   return history_loaded;
  }

bool DailyLimitsAllow()
  {
   double realized,floating;
   if(!TodayStats(realized,floating))
     {
      g_last_reason="Rejected: unable to read today's trade history";
      return false;
     }
   double equity=AccountInfoDouble(ACCOUNT_EQUITY);
   double start_balance=MathMax(1.0,equity-realized-floating);
   if(realized+floating<=-start_balance*InpMaximumDailyLossPercent/100.0)
     {
      g_last_reason="Rejected: maximum daily loss reached";
      return false;
     }
   if(start_balance-equity>=start_balance*InpMaximumDailyDrawdownPercent/100.0)
     {
      g_last_reason="Rejected: maximum daily drawdown reached";
      return false;
     }
   return true;
  }

int TodayTradeCount()
  {
   MqlDateTime now;
   TimeToStruct(TimeCurrent(),now);
   now.hour=0; now.min=0; now.sec=0;
   if(!HistorySelect(StructToTime(now),TimeCurrent())) return -1;
   int trades=0;
   for(int i=0;i<HistoryDealsTotal();i++)
     {
      ulong deal=HistoryDealGetTicket(i);
      if(deal==0 || (ulong)HistoryDealGetInteger(deal,DEAL_MAGIC)!=InpMagicNumber) continue;
      ENUM_DEAL_ENTRY entry=(ENUM_DEAL_ENTRY)HistoryDealGetInteger(deal,DEAL_ENTRY);
      if(entry==DEAL_ENTRY_IN || entry==DEAL_ENTRY_INOUT) trades++;
     }
   return trades;
  }

double PositionRiskMoney(const ulong ticket)
  {
   if(!PositionSelectByTicket(ticket)) return 0.0;
   string symbol=PositionGetString(POSITION_SYMBOL);
   double entry=PositionGetDouble(POSITION_PRICE_OPEN);
   double stop=PositionGetDouble(POSITION_SL);
   double volume=PositionGetDouble(POSITION_VOLUME);
   if(stop<=0.0) return AccountInfoDouble(ACCOUNT_EQUITY);
   ENUM_POSITION_TYPE pos_type=(ENUM_POSITION_TYPE)PositionGetInteger(POSITION_TYPE);
   ENUM_ORDER_TYPE order_type=pos_type==POSITION_TYPE_BUY?ORDER_TYPE_BUY:ORDER_TYPE_SELL;
   double loss=0.0;
   if(!OrderCalcProfit(order_type,symbol,volume,entry,stop,loss))
      return AccountInfoDouble(ACCOUNT_EQUITY);
   return MathAbs(loss);
  }

double CurrentOpenRiskMoney()
  {
   double risk=0.0;
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket>0) risk+=PositionRiskMoney(ticket);
     }
   return risk;
  }

double CorrelatedOpenRiskMoney(const string symbol,int &position_count)
  {
   position_count=0;
   string base=SymbolInfoString(symbol,SYMBOL_CURRENCY_BASE);
   string quote=SymbolInfoString(symbol,SYMBOL_CURRENCY_PROFIT);
   double risk=0.0;
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0) continue;
      string open_symbol=PositionGetString(POSITION_SYMBOL);
      string open_base=SymbolInfoString(open_symbol,SYMBOL_CURRENCY_BASE);
      string open_quote=SymbolInfoString(open_symbol,SYMBOL_CURRENCY_PROFIT);
      bool shared=open_symbol==symbol ||
                  (base!="" && (base==open_base || base==open_quote)) ||
                  (quote!="" && (quote==open_base || quote==open_quote));
      if(shared)
        {
         position_count++;
         risk+=PositionRiskMoney(ticket);
        }
     }
   return risk;
  }

bool TradingPermission(const string symbol,const ENUM_BELLY_DIRECTION direction,string &reason)
  {
   if(!InpAutoTrading || InpVisualOnly) { reason="Visual-only mode"; return false; }
   if(!TerminalInfoInteger(TERMINAL_TRADE_ALLOWED) || !MQLInfoInteger(MQL_TRADE_ALLOWED))
     { reason="Terminal or EA trading permission is disabled"; return false; }
   if(!AccountInfoInteger(ACCOUNT_TRADE_ALLOWED)) { reason="Account trading is disabled"; return false; }
   if(!InSession()) { reason="Outside configured trading session"; return false; }
   if(!DailyLimitsAllow()) { reason=g_last_reason; return false; }
   int daily_trades=TodayTradeCount();
   if(daily_trades<0) { reason="Unable to read daily trade history"; return false; }
   if(daily_trades>=InpMaximumDailyTrades) { reason="Maximum daily trades reached"; return false; }
   if(CountOurPositions()>=InpMaximumOpenTrades) { reason="Maximum open positions reached"; return false; }
   if(CountOurPositions(symbol)>=InpMaximumTradesPerSymbol) { reason="Maximum positions for symbol reached"; return false; }
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || PositionGetString(POSITION_SYMBOL)!=symbol ||
         (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      ENUM_POSITION_TYPE existing=(ENUM_POSITION_TYPE)PositionGetInteger(POSITION_TYPE);
      bool opposite=(existing==POSITION_TYPE_BUY && direction==BELLY_SELL) ||
                    (existing==POSITION_TYPE_SELL && direction==BELLY_BUY);
      if(opposite && (!InpAllowOppositeStrategyPositions ||
         AccountInfoInteger(ACCOUNT_MARGIN_MODE)!=ACCOUNT_MARGIN_MODE_RETAIL_HEDGING))
        { reason="Opposite strategy position conflict"; return false; }
     }
   int correlated_positions=0;
   CorrelatedOpenRiskMoney(symbol,correlated_positions);
   if(correlated_positions>=InpMaximumCorrelatedPositions)
     { reason="Maximum correlated positions reached"; return false; }
   if(AccountInfoInteger(ACCOUNT_MARGIN_MODE)!=ACCOUNT_MARGIN_MODE_RETAIL_HEDGING)
     {
      for(int i=PositionsTotal()-1;i>=0;i--)
        {
         ulong ticket=PositionGetTicket(i);
         if(ticket>0 && PositionGetString(POSITION_SYMBOL)==symbol &&
            (ulong)PositionGetInteger(POSITION_MAGIC)==InpMagicNumber)
           {
            reason="Netting account: this EA allows one aggregated position per symbol; independent entries are unavailable";
            return false;
           }
         if(ticket>0 && PositionGetString(POSITION_SYMBOL)==symbol &&
            (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber)
           { reason="Netting account: another strategy already owns this symbol"; return false; }
        }
     }
   long trade_mode=SymbolInfoInteger(symbol,SYMBOL_TRADE_MODE);
   if(trade_mode==SYMBOL_TRADE_MODE_DISABLED || trade_mode==SYMBOL_TRADE_MODE_CLOSEONLY)
     { reason="Symbol is not open for new trades"; return false; }
   if((trade_mode==SYMBOL_TRADE_MODE_LONGONLY && direction==BELLY_SELL) ||
      (trade_mode==SYMBOL_TRADE_MODE_SHORTONLY && direction==BELLY_BUY))
     { reason="Broker symbol trade mode blocks this direction"; return false; }
   MqlTick tick;
   if(!SymbolInfoTick(symbol,tick) || tick.ask<=0.0 || tick.bid<=0.0)
     { reason="No valid market quote"; return false; }
   double point=SymbolInfoDouble(symbol,SYMBOL_POINT);
   if(point<=0.0 || (tick.ask-tick.bid)/point>InpMaximumSpreadPoints)
     { reason="Spread exceeds configured maximum"; return false; }
   reason="Trading checks passed";
   return true;
  }

int CountPositionsWithCommentToken(const string token)
  {
   int total=0;
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      string comment=PositionGetString(POSITION_COMMENT);
      bool matched=StringFind(comment,token)>=0;
      if(token=="SCALP") matched=matched || StringFind(comment,"S ")==0;
      if(token=="INTRADAY") matched=matched || StringFind(comment,"I ")==0;
      if(token=="HOLD") matched=matched || StringFind(comment,"H ")==0;
      if(matched) total++;
     }
   return total;
  }

int CountPositionsForStrategy(const ENUM_SIGNAL_STRATEGY strategy)
  {
   string token=StrategyName(strategy);
   string short_token=strategy==SIGNAL_STRATEGY_BELLY?"B:":
                      (strategy==SIGNAL_STRATEGY_SPIKE?"P:":"A:");
   int total=0;
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      string comment=PositionGetString(POSITION_COMMENT);
      if(StringFind(comment,token)>=0 || StringFind(comment,short_token)>=0) total++;
     }
   return total;
  }

void DrawRectangle(const long chart,const string name,const datetime left,const datetime right,const double upper,
                   const double lower,const color zone_color,const string label)
  {
   if(ObjectFind(chart,name)<0) ObjectCreate(chart,name,OBJ_RECTANGLE,0,left,upper,right,lower);
   else
     {
      ObjectMove(chart,name,0,left,upper);
      ObjectMove(chart,name,1,right,lower);
     }
   ObjectSetInteger(chart,name,OBJPROP_COLOR,(long)ColorToARGB(zone_color,45));
   ObjectSetInteger(chart,name,OBJPROP_FILL,true);
   ObjectSetInteger(chart,name,OBJPROP_BACK,true);
   ObjectSetInteger(chart,name,OBJPROP_STYLE,StringFind(label,"tested")>=0?STYLE_DOT:STYLE_SOLID);
   ObjectSetInteger(chart,name,OBJPROP_WIDTH,2);
   ObjectSetInteger(chart,name,OBJPROP_SELECTABLE,false);
   ObjectSetInteger(chart,name,OBJPROP_HIDDEN,true);
   ObjectSetString(chart,name,OBJPROP_TOOLTIP,"");
  }

void DrawSingleEma(const long chart,const string symbol,const MqlRates &rates[],
                   const int count,const int period,const color line_color,
                   const int width)
  {
   if(count<3) return;
   double values[];
   if(ArrayResize(values,count)!=count) return;
   values[count-1]=rates[count-1].close;
   double alpha=2.0/(period+1.0);
   for(int bar=count-2;bar>=0;bar--)
      values[bar]=alpha*rates[bar].close+(1.0-alpha)*values[bar+1];
   for(int bar=count-2;bar>=0;bar--)
     {
      string name=g_prefix+"EMA_"+IntegerToString(period)+"_"+
                  IntegerToString((long)rates[bar].time);
      if(ObjectFind(chart,name)<0)
        {
         if(!ObjectCreate(chart,name,OBJ_TREND,0,rates[bar+1].time,
                          values[bar+1],rates[bar].time,values[bar]))
           {
            Print("Unable to draw EMA ",period," for ",symbol,
                  "; error ",GetLastError());
            continue;
           }
        }
      else if(bar==0)
        {
         ObjectMove(chart,name,0,rates[bar+1].time,values[bar+1]);
         ObjectMove(chart,name,1,rates[bar].time,values[bar]);
        }
      ObjectSetInteger(chart,name,OBJPROP_COLOR,line_color);
      ObjectSetInteger(chart,name,OBJPROP_WIDTH,width);
      ObjectSetInteger(chart,name,OBJPROP_RAY_RIGHT,false);
      ObjectSetInteger(chart,name,OBJPROP_SELECTABLE,false);
      ObjectSetInteger(chart,name,OBJPROP_HIDDEN,true);
     }
  }

void DrawEmaRibbon(const long chart,const string symbol,const MqlRates &rates[],
                   const int count)
  {
   if(chart<=0 || count<3) return;
   int periods[5]={9,21,50,100,200};
   color colors[5]={clrWhite,clrYellow,clrLightSkyBlue,clrGold,clrRed};
   int widths[5]={1,1,2,1,2};
   for(int index=0;index<5;index++)
      DrawSingleEma(chart,symbol,rates,count,periods[index],colors[index],widths[index]);
  }

void UpdateLiveEmaSegments(const long chart,const string symbol)
  {
   MqlRates rates[];
   ArraySetAsSeries(rates,true);
   if(CopyRates(symbol,PERIOD_M1,0,2,rates)<2) return;
   int periods[5]={9,21,50,100,200};
   color colors[5]={clrWhite,clrYellow,clrLightSkyBlue,clrGold,clrRed};
   int widths[5]={1,1,2,1,2};
   for(int index=0;index<5;index++)
     {
      int handle=iMA(symbol,PERIOD_M1,periods[index],0,MODE_EMA,PRICE_CLOSE);
      if(handle==INVALID_HANDLE) continue;
      double values[];
      ArraySetAsSeries(values,true);
      int copied=CopyBuffer(handle,0,0,2,values);
      IndicatorRelease(handle);
      if(copied<2) continue;
      string name=g_prefix+"EMA_"+IntegerToString(periods[index])+"_"+
                  IntegerToString((long)rates[0].time);
      if(ObjectFind(chart,name)<0 &&
         !ObjectCreate(chart,name,OBJ_TREND,0,rates[1].time,values[1],
                       rates[0].time,values[0])) continue;
      ObjectMove(chart,name,0,rates[1].time,values[1]);
      ObjectMove(chart,name,1,rates[0].time,values[0]);
      ObjectSetInteger(chart,name,OBJPROP_COLOR,colors[index]);
      ObjectSetInteger(chart,name,OBJPROP_WIDTH,widths[index]);
      ObjectSetInteger(chart,name,OBJPROP_RAY_RIGHT,false);
      ObjectSetInteger(chart,name,OBJPROP_SELECTABLE,false);
      ObjectSetInteger(chart,name,OBJPROP_HIDDEN,true);
     }
  }

bool DrawStructureLevel(const long chart,const MqlRates &rates[],
                        const int count,const int shift,const bool resistance,
                        const bool equal_level)
  {
   if(chart<=0 || shift<1 || shift>=count) return false;
   double price=resistance?rates[shift].high:rates[shift].low;
   if(price<=0.0) return false;
   string kind=equal_level?"EQUAL":(resistance?"RES":"SUP");
   string name=g_prefix+"STRUCT_"+kind+"_"+IntegerToString((long)rates[shift].time);
   datetime right=TimeCurrent()+(datetime)(PeriodSeconds(PERIOD_M1)*InpStructureLookbackBars);
   int confirmation_shift=shift-InpPivotLeftRight;
   if(confirmation_shift<1) confirmation_shift=1;
   datetime confirmed_time=rates[confirmation_shift].time;
   if(ObjectFind(chart,name)<0 &&
      !ObjectCreate(chart,name,OBJ_TREND,0,confirmed_time,price,right,price))
      return false;
   ObjectMove(chart,name,0,confirmed_time,price);
   ObjectMove(chart,name,1,right,price);
   ObjectSetInteger(chart,name,OBJPROP_RAY_RIGHT,true);
   ObjectSetInteger(chart,name,OBJPROP_COLOR,equal_level?clrDarkOrange:
                    (resistance?clrIndianRed:clrMediumSeaGreen));
   ObjectSetInteger(chart,name,OBJPROP_STYLE,equal_level?STYLE_DASHDOT:STYLE_DOT);
   ObjectSetInteger(chart,name,OBJPROP_WIDTH,equal_level?2:1);
   ObjectSetInteger(chart,name,OBJPROP_BACK,true);
   ObjectSetInteger(chart,name,OBJPROP_SELECTABLE,false);
   ObjectSetInteger(chart,name,OBJPROP_HIDDEN,true);
   ObjectSetString(chart,name,OBJPROP_TOOLTIP,"");
   return true;
  }

void DrawStructureLevels(const long chart,const MqlRates &rates[],const int count)
  {
   int radius=MathMax(1,InpPivotLeftRight);
   int lookback=MathMin(count-radius-1,InpStructureLookbackBars);
   if(lookback<=radius+2) return;
   for(int index=ObjectsTotal(chart)-1;index>=0;index--)
     {
      string name=ObjectName(chart,index);
      if(StringFind(name,g_prefix+"STRUCT_")==0) ObjectDelete(chart,name);
     }
   int drawn=0;
   double atr=MeanTrueRange(rates,1,MathMin(14,count-2));
   double equal_distance=atr*InpEqualLevelToleranceATR;
   double drawn_highs[],drawn_lows[];
   for(int shift=radius+2;shift<lookback && drawn<InpMaximumStructureLevels;shift++)
     {
      bool high_pivot=IsPivot(rates,count,shift,radius,true);
      bool low_pivot=IsPivot(rates,count,shift,radius,false);
      if(high_pivot)
        {
         bool equal=false;
         for(int older=shift+radius+1;older<lookback;older++)
            if(IsPivot(rates,count,older,radius,true) &&
               MathAbs(rates[shift].high-rates[older].high)<=equal_distance)
              {
               equal=true;
               break;
              }
         bool duplicate=false;
         for(int prior=0;prior<ArraySize(drawn_highs);prior++)
            if(MathAbs(rates[shift].high-drawn_highs[prior])<=equal_distance)
              {
               duplicate=true;
               break;
              }
         if(!duplicate && DrawStructureLevel(chart,rates,count,shift,true,equal))
           {
            int size=ArraySize(drawn_highs);
            ArrayResize(drawn_highs,size+1);
            drawn_highs[size]=rates[shift].high;
            drawn++;
           }
        }
      if(low_pivot && drawn<InpMaximumStructureLevels)
        {
         bool equal=false;
         for(int older=shift+radius+1;older<lookback;older++)
            if(IsPivot(rates,count,older,radius,false) &&
               MathAbs(rates[shift].low-rates[older].low)<=equal_distance)
              {
               equal=true;
               break;
              }
         bool duplicate=false;
         for(int prior=0;prior<ArraySize(drawn_lows);prior++)
            if(MathAbs(rates[shift].low-drawn_lows[prior])<=equal_distance)
              {
               duplicate=true;
               break;
              }
         if(!duplicate && DrawStructureLevel(chart,rates,count,shift,false,equal))
           {
            int size=ArraySize(drawn_lows);
            ArrayResize(drawn_lows,size+1);
            drawn_lows[size]=rates[shift].low;
            drawn++;
           }
        }
     }
  }

void DrawStructureBreaks(const long chart,const MqlRates &rates[],const int count)
  {
   int radius=MathMax(1,InpPivotLeftRight);
   int oldest=MathMin(count-radius-1,InpStructureLookbackBars);
   for(int shift=oldest-1;shift>=1;shift--)
     {
      int swing_high=-1,swing_low=-1;
      for(int pivot=shift+radius+1;pivot<oldest;pivot++)
        {
         if(swing_high<0 && IsPivot(rates,count,pivot,radius,true))
            swing_high=pivot;
         if(swing_low<0 && IsPivot(rates,count,pivot,radius,false))
            swing_low=pivot;
         if(swing_high>=0 && swing_low>=0) break;
        }
      if(swing_high<0 || swing_low<0) continue;
      ENUM_BELLY_DIRECTION direction=BELLY_NONE;
      if(rates[shift].close>rates[swing_high].high &&
         rates[shift+1].close<=rates[swing_high].high)
         direction=BELLY_BUY;
      else if(rates[shift].close<rates[swing_low].low &&
              rates[shift+1].close>=rates[swing_low].low)
         direction=BELLY_SELL;
      if(direction==BELLY_NONE) continue;
      ENUM_BELLY_DIRECTION before=MarketStructureBiasAt(rates,count,shift+1);
      bool change=before!=BELLY_NONE && before!=direction;
      string name=g_prefix+(change?"CHOCH_":"BOS_")+
                  IntegerToString((long)rates[shift].time);
      if(ObjectFind(chart,name)>=0) continue;
      double price=direction==BELLY_BUY?rates[shift].low:rates[shift].high;
      if(!ObjectCreate(chart,name,OBJ_ARROW,0,rates[shift].time,price)) continue;
      ObjectSetInteger(chart,name,OBJPROP_ARROWCODE,direction==BELLY_BUY?221:222);
      ObjectSetInteger(chart,name,OBJPROP_COLOR,change?clrGold:clrDeepSkyBlue);
      ObjectSetInteger(chart,name,OBJPROP_WIDTH,1);
      ObjectSetInteger(chart,name,OBJPROP_SELECTABLE,false);
      ObjectSetInteger(chart,name,OBJPROP_HIDDEN,true);
      ObjectSetString(chart,name,OBJPROP_TOOLTIP,"");
     }
  }

void DrawReactionZones(const long chart,const MqlRates &rates[],const int count)
  {
   string prefix=g_prefix+"REACTION_";
   for(int index=ObjectsTotal(chart)-1;index>=0;index--)
     {
      string name=ObjectName(chart,index);
      if(StringFind(name,prefix)==0) ObjectDelete(chart,name);
     }
   int window=12;
   if(count<window+3) return;
   int zones_drawn=0;
   double atr=MeanTrueRange(rates,1,14);
   if(atr<=0.0) return;
   for(int end_shift=window;end_shift>=1 && zones_drawn<InpMaximumReactionZones;end_shift--)
     {
      double high=rates[end_shift].high,low=rates[end_shift].low;
      for(int bar=end_shift;bar<end_shift+window;bar++)
        {
         high=MathMax(high,rates[bar].high);
         low=MathMin(low,rates[bar].low);
        }
      if(high-low>atr*2.5) continue;
      int touches=0;
      for(int bar=end_shift;bar<end_shift+window;bar++)
         if(rates[bar].high>=high-atr*0.2 || rates[bar].low<=low+atr*0.2)
            touches++;
      if(touches<3) continue;
      datetime right=TimeCurrent()+(datetime)(PeriodSeconds(PERIOD_M1)*100);
      string name=prefix+IntegerToString((long)rates[end_shift+window-1].time);
      if(ObjectFind(chart,name)<0)
         ObjectCreate(chart,name,OBJ_RECTANGLE,0,
                      rates[end_shift+window-1].time,high,right,low);
      else
        {
         ObjectMove(chart,name,0,rates[end_shift+window-1].time,high);
         ObjectMove(chart,name,1,right,low);
        }
      ObjectSetInteger(chart,name,OBJPROP_COLOR,(long)ColorToARGB(clrSteelBlue,30));
      ObjectSetInteger(chart,name,OBJPROP_FILL,true);
      ObjectSetInteger(chart,name,OBJPROP_BACK,true);
      ObjectSetInteger(chart,name,OBJPROP_SELECTABLE,false);
      ObjectSetInteger(chart,name,OBJPROP_HIDDEN,true);
      ObjectSetString(chart,name,OBJPROP_TOOLTIP,"");
      zones_drawn++;
     }
  }

void DrawReferenceLiquidity(const long chart,const string symbol)
  {
   MqlRates daily[];
   ArraySetAsSeries(daily,true);
   if(CopyRates(symbol,PERIOD_D1,1,1,daily)!=1) return;
   string prefix=g_prefix+"LIQ_"+IntegerToString(SymbolHash(symbol))+"_";
   string names[2]={prefix+"PDH",prefix+"PDL"};
   double prices[2]={daily[0].high,daily[0].low};
   color colors[2]={clrDarkOrange,clrSteelBlue};
   for(int index=0;index<2;index++)
     {
      if(ObjectFind(chart,names[index])<0 &&
         !ObjectCreate(chart,names[index],OBJ_HLINE,0,0,prices[index])) continue;
      ObjectSetDouble(chart,names[index],OBJPROP_PRICE,prices[index]);
      ObjectSetInteger(chart,names[index],OBJPROP_COLOR,colors[index]);
      ObjectSetInteger(chart,names[index],OBJPROP_STYLE,STYLE_DASH);
      ObjectSetInteger(chart,names[index],OBJPROP_WIDTH,1);
      ObjectSetInteger(chart,names[index],OBJPROP_BACK,true);
      ObjectSetInteger(chart,names[index],OBJPROP_SELECTABLE,false);
      ObjectSetInteger(chart,names[index],OBJPROP_HIDDEN,true);
      ObjectSetString(chart,names[index],OBJPROP_TOOLTIP,"");
     }
  }

void DrawChartAnalysis(const long chart,const string symbol)
  {
   if(chart<=0) return;
   int bars=Bars(symbol,PERIOD_M1);
   if(bars<220) return;
   datetime current=iTime(symbol,PERIOD_M1,0);
   datetime oldest=iTime(symbol,PERIOD_M1,bars-1);
   if(current<=0 || oldest<=0) return;
   string owner=g_prefix+"VIS_"+IntegerToString(SymbolHash(symbol))+"_"+
                IntegerToString(chart);
   string bar_key=owner+"_BAR",old_key=owner+"_OLDEST";
   bool history_loaded=GlobalVariableCheck(old_key) &&
      (datetime)GlobalVariableGet(old_key)==oldest;
   if(GlobalVariableCheck(bar_key) && GlobalVariableCheck(old_key) &&
      (datetime)GlobalVariableGet(bar_key)==current &&
      (datetime)GlobalVariableGet(old_key)==oldest)
     {
      UpdateLiveEmaSegments(chart,symbol);
      return;
     }
   MqlRates rates[];
   ArraySetAsSeries(rates,true);
   int copied=CopyRates(symbol,PERIOD_M1,0,bars,rates);
   if(copied<220) return;
   if(!history_loaded) DrawEmaRibbon(chart,symbol,rates,copied);
   else UpdateLiveEmaSegments(chart,symbol);
   BellyZone zones[];
   BuildZones(rates,copied,zones);
   string active_zones[];
   ArrayResize(active_zones,ArraySize(zones));
   for(int i=0;i<ArraySize(zones);i++)
     {
      string name=g_prefix+"ZONE_"+(zones[i].supply?"SUPPLY_":"DEMAND_")+
                  IntegerToString((long)zones[i].origin);
      active_zones[i]=name;
      datetime right=TimeCurrent()+(datetime)(PeriodSeconds(PERIOD_M1)*200);
      int pivot_shift=iBarShift(symbol,PERIOD_M1,zones[i].origin,true);
      datetime confirmed_time=zones[i].origin;
      if(pivot_shift>InpPivotLeftRight)
         confirmed_time=iTime(symbol,PERIOD_M1,
                              pivot_shift-MathMax(InpPivotLeftRight,InpDisplacementBars));
      DrawRectangle(chart,name,confirmed_time,right,zones[i].upper,zones[i].lower,
                    zones[i].supply?clrFireBrick:clrForestGreen,"");
     }
   for(int index=ObjectsTotal(chart)-1;index>=0;index--)
     {
      string name=ObjectName(chart,index);
      if(StringFind(name,g_prefix+"ZONE_")!=0) continue;
      bool active=false;
      for(int z=0;z<ArraySize(active_zones);z++)
         if(active_zones[z]==name) { active=true; break; }
      if(!active) ObjectDelete(chart,name);
     }
   DrawStructureLevels(chart,rates,copied);
   DrawStructureBreaks(chart,rates,copied);
   DrawReactionZones(chart,rates,copied);
   DrawReferenceLiquidity(chart,symbol);
   GlobalVariableSet(bar_key,(double)current);
   GlobalVariableSet(old_key,(double)oldest);
  }

void DrawTradeLines()
  {
   string names[4]={g_prefix+"ENTRY",g_prefix+"STOP",g_prefix+"TARGET",g_prefix+"BE"};
   for(int i=0;i<4;i++) ObjectDelete(0,names[i]);
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || PositionGetString(POSITION_SYMBOL)!=_Symbol ||
         (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      double entry=PositionGetDouble(POSITION_PRICE_OPEN);
      double stop=PositionGetDouble(POSITION_SL);
      double target=PositionGetDouble(POSITION_TP);
      ObjectCreate(0,names[0],OBJ_HLINE,0,0,entry);
      ObjectSetInteger(0,names[0],OBJPROP_COLOR,clrDodgerBlue);
      if(stop>0.0) { ObjectCreate(0,names[1],OBJ_HLINE,0,0,stop); ObjectSetInteger(0,names[1],OBJPROP_COLOR,clrTomato); }
      if(target>0.0) { ObjectCreate(0,names[2],OBJ_HLINE,0,0,target); ObjectSetInteger(0,names[2],OBJPROP_COLOR,clrLimeGreen); }
      if(InpEnableBreakEven) { ObjectCreate(0,names[3],OBJ_HLINE,0,0,entry); ObjectSetInteger(0,names[3],OBJPROP_COLOR,clrGold); }
      break;
     }
  }

void DrawDashboard(const ENUM_BELLY_DIRECTION h1_direction,const ENUM_BELLY_DIRECTION m15_direction,
                   const string supply_info,const string demand_info,const double realized,const double floating)
  {
   if(!InpShowDashboard) { Comment(""); return; }
   string h1=h1_direction==BELLY_BUY?"Bullish":(h1_direction==BELLY_SELL?"Bearish":"Neutral");
   string m15=m15_direction==BELLY_BUY?"Bullish":(m15_direction==BELLY_SELL?"Bearish":"Neutral");
   double equity=AccountInfoDouble(ACCOUNT_EQUITY);
   string permitted=InpAutoTrading && !InpVisualOnly ? "AUTO" : "VISUAL ONLY";
   string trade_permission=TerminalInfoInteger(TERMINAL_TRADE_ALLOWED) &&
      MQLInfoInteger(MQL_TRADE_ALLOWED) && AccountInfoInteger(ACCOUNT_TRADE_ALLOWED)?
      "PERMITTED":"DISABLED";
   Comment(StringFormat("SNIPER GURU FX | BELLY SYSTEM\n%s | chart %s | entry %s | confirmation %s\n"
                        "H1 direction: %s | M15 direction: %s\nSupply: %s\nDemand: %s\n"
                        "Latest buy: %s | latest sell: %s\nConfirmation mode: %s | permission: %s\n"
                        "Strategy: %s | signal strength: %d | positions: %d (Scalp %d / Intraday %d / Hold %d) | balance %.2f | equity %.2f\n"
                        "Terminal trade permission: %s\n"
                        "Daily P/L %.2f | floating %.2f\nReason: %s",
                        _Symbol,EnumToString((ENUM_TIMEFRAMES)_Period),EnumToString(InpEntryTimeframe),
                        EnumToString(InpConfirmationTimeframe),h1,m15,supply_info,demand_info,
                        g_last_buy,g_last_sell,EnumToString((ENUM_BELLY_MODE)InpMode),permitted,
                        EnumToString((ENUM_TRADING_STRATEGY_MODE)InpStrategyMode),
                        g_last_signal_strength,CountOurPositions(),
                        CountPositionsWithCommentToken("SCALP"),
                        CountPositionsWithCommentToken("INTRADAY"),
                        CountPositionsWithCommentToken("HOLD"),
                        AccountInfoDouble(ACCOUNT_BALANCE),
                        equity,trade_permission,realized+floating,floating,g_last_reason));
  }

void SetZoneDescriptions(const string symbol,const BellyZone &zones[],
                         string &supply_info,string &demand_info)
  {
   supply_info="None"; demand_info="None";
   double price=SymbolInfoDouble(symbol,SYMBOL_BID);
   double best_supply=DBL_MAX,best_demand=DBL_MAX;
   for(int i=0;i<ArraySize(zones);i++)
     {
      double distance=MathAbs(price-(zones[i].lower+zones[i].upper)*0.5);
      string info=StringFormat("%.5f-%.5f (%s, strength %d)",zones[i].lower,zones[i].upper,
                               zones[i].fresh?"fresh":"retested",zones[i].strength);
      if(zones[i].supply && distance<best_supply) { best_supply=distance; supply_info=info; }
      if(!zones[i].supply && distance<best_demand) { best_demand=distance; demand_info=info; }
     }
  }

bool H1Allows(const ENUM_BELLY_DIRECTION direction,const BellySignal &h1)
  {
   if(!InpEnableH1Confirmation || InpMode==BELLY_M15_INDEPENDENT) return true;
   if(InpMode==BELLY_STRICT_H1_M15) return h1.direction==direction;
   return h1.direction==BELLY_NONE || h1.direction==direction;
  }

void CloseAgainstH1(const string symbol,const ENUM_BELLY_DIRECTION h1_direction)
  {
   if(!InpAutoTrading || InpVisualOnly || !InpExitOnOppositeH1 ||
      h1_direction==BELLY_NONE) return;
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || PositionGetString(POSITION_SYMBOL)!=symbol ||
         (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      if(StringFind(PositionGetString(POSITION_COMMENT),"HOLD")>=0) continue;
      ENUM_POSITION_TYPE type=(ENUM_POSITION_TYPE)PositionGetInteger(POSITION_TYPE);
      bool opposite=(type==POSITION_TYPE_BUY && h1_direction==BELLY_SELL) ||
                    (type==POSITION_TYPE_SELL && h1_direction==BELLY_BUY);
      if(opposite && (!g_trade.PositionClose(ticket) || !TradeRequestSucceeded()))
         Print("H1 opposite-signal close failed for ",symbol," ticket ",ticket,
               " retcode ",g_trade.ResultRetcode(),": ",
               g_trade.ResultRetcodeDescription());
     }
  }

double RiskDistanceATR(const MqlRates &rates[],const int count)
  {
   return MeanTrueRange(rates,1,MathMin(14,count-2));
  }

long FindOrOpenSymbolChart(const string symbol)
  {
   long chart=ChartFirst();
   while(chart>=0)
     {
      if(ChartSymbol(chart)==symbol)
        {
         ApplyCleanChart(chart,symbol);
         return chart;
        }
      chart=ChartNext(chart);
     }
   if(!InpOpenSignalCharts) return 0;
   ResetLastError();
   chart=ChartOpen(symbol,PERIOD_M1);
   if(chart==0)
      Print("Unable to open chart for signal display on ",symbol,
            "; error ",GetLastError(),". The signal remains in the EA's scan state.");
   else
     {
      ApplyCleanChart(chart,symbol);
      RestoreExecutionHistoryMarkers(symbol);
      RestoreSpikePredictionMarkers(symbol);
     }
   return chart;
  }

bool ApplyCleanChart(const long chart,const string symbol)
  {
   if(chart<0) return false;
   ChartSetInteger(chart,CHART_MODE,CHART_CANDLES);
   ChartSetInteger(chart,CHART_SHOW_GRID,false);
   ChartSetInteger(chart,CHART_COLOR_BACKGROUND,clrBlack);
   ChartSetInteger(chart,CHART_COLOR_FOREGROUND,clrWhite);
   ChartSetInteger(chart,CHART_COLOR_CANDLE_BULL,clrLimeGreen);
   ChartSetInteger(chart,CHART_COLOR_CHART_UP,clrLimeGreen);
   ChartSetInteger(chart,CHART_COLOR_CANDLE_BEAR,clrOrangeRed);
   ChartSetInteger(chart,CHART_COLOR_CHART_DOWN,clrOrangeRed);
   ChartSetInteger(chart,CHART_SHOW_OHLC,false);
   ChartSetInteger(chart,CHART_SHOW_BID_LINE,false);
   ChartSetInteger(chart,CHART_SHOW_ASK_LINE,false);
   ChartSetInteger(chart,CHART_SHOW_LAST_LINE,false);
   ChartSetInteger(chart,CHART_SHOW_TRADE_LEVELS,false);
   for(int object_index=ObjectsTotal(chart)-1;object_index>=0;object_index--)
     {
      string object_name=ObjectName(chart,object_index);
      if(StringFind(object_name,g_prefix+"SCAN_")==0 ||
         StringFind(object_name,g_prefix+"TRADE_PANEL_")==0 ||
         StringFind(object_name,g_prefix+"TREND_")==0)
         ObjectDelete(chart,object_name);
     }
   DrawChartAnalysis(chart,symbol);
   ScanHistoricalChart(chart,symbol);
   ChartRedraw(chart);
   return true;
  }

void DrawEntryOnSymbolChart(const string symbol,const ENUM_BELLY_DIRECTION direction,
                            const ENUM_SIGNAL_STRATEGY strategy,const string signal_name,
                            const double entry,const double stop,const double target,
                            const double target1,const double target2,
                            const ulong line_ticket,const ulong deal_ticket,
                            const datetime execution_time)
  {
   long chart=FindOrOpenSymbolChart(symbol);
   if(chart==0) return;
   string key=g_prefix+"ENTRY_"+IntegerToString((long)line_ticket);
   string mark=g_prefix+"ENTRY_DEAL_"+IntegerToString((long)deal_ticket)+"_ARROW";
   string label=g_prefix+"ENTRY_DEAL_"+IntegerToString((long)deal_ticket)+"_LABEL";
   string marker_text=StringFormat("%s %s %s | %s | FILL @ %s | %s",
      symbol,direction==BELLY_BUY?"BUY":"SELL",StrategyName(strategy),signal_name,
      DoubleToString(entry,(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS)),
      TimeToString(execution_time,TIME_DATE|TIME_MINUTES));
   bool marker_exists=ObjectFind(chart,mark)>=0;
   datetime when=execution_time;
   if(!marker_exists)
     {
      ObjectCreate(chart,mark,OBJ_ARROW,0,when,entry);
      ObjectSetInteger(chart,mark,OBJPROP_ARROWCODE,direction==BELLY_BUY?233:234);
      ObjectSetInteger(chart,mark,OBJPROP_COLOR,direction==BELLY_BUY?clrLimeGreen:clrTomato);
      ObjectSetInteger(chart,mark,OBJPROP_WIDTH,3);
     }
   if(ObjectFind(chart,label)<0) ObjectCreate(chart,label,OBJ_TEXT,0,when,entry);
   ObjectSetString(chart,label,OBJPROP_TEXT,marker_text);
   ObjectSetInteger(chart,label,OBJPROP_COLOR,direction==BELLY_BUY?clrLimeGreen:clrTomato);
   string sl=key+"_SL";
   ObjectCreate(chart,sl,OBJ_HLINE,0,0,stop);
   ObjectSetInteger(chart,sl,OBJPROP_COLOR,clrTomato);
   string tp=key+"_TP";
   ObjectCreate(chart,tp,OBJ_HLINE,0,0,target);
   ObjectSetInteger(chart,tp,OBJPROP_COLOR,clrLimeGreen);
   if(target1>0.0)
     {
      string tp1=key+"_TP1";
      ObjectCreate(chart,tp1,OBJ_HLINE,0,0,target1);
      ObjectSetInteger(chart,tp1,OBJPROP_COLOR,clrSeaGreen);
     }
   if(target2>0.0)
     {
      string tp2=key+"_TP2";
      ObjectCreate(chart,tp2,OBJ_HLINE,0,0,target2);
      ObjectSetInteger(chart,tp2,OBJPROP_COLOR,clrMediumSeaGreen);
     }
   string be=key+"_BE";
   ObjectCreate(chart,be,OBJ_HLINE,0,0,entry);
   ObjectSetInteger(chart,be,OBJPROP_COLOR,clrGold);
   ChartRedraw(chart);
  }

string ExecutionCommentFromDeal(const ulong deal_ticket)
  {
   string comment=HistoryDealGetString(deal_ticket,DEAL_COMMENT);
   if(comment!="") return comment;
   ulong order=(ulong)HistoryDealGetInteger(deal_ticket,DEAL_ORDER);
   if(order>0 && HistoryOrderSelect(order))
      comment=HistoryOrderGetString(order,ORDER_COMMENT);
   return comment;
  }

void DrawExecutionHistoryMarker(const ulong deal_ticket)
  {
   if(deal_ticket==0) return;
   string symbol=HistoryDealGetString(deal_ticket,DEAL_SYMBOL);
   if(symbol=="") return;
   ENUM_DEAL_TYPE deal_type=(ENUM_DEAL_TYPE)HistoryDealGetInteger(deal_ticket,DEAL_TYPE);
   if(deal_type!=DEAL_TYPE_BUY && deal_type!=DEAL_TYPE_SELL) return;
   ENUM_BELLY_DIRECTION direction=deal_type==DEAL_TYPE_BUY?BELLY_BUY:BELLY_SELL;
   string comment=ExecutionCommentFromDeal(deal_ticket);
   ENUM_SIGNAL_STRATEGY strategy=SIGNAL_STRATEGY_NONE;
   if(StringFind(comment,"B:")>=0 || StringFind(comment,"Belly:")>=0)
      strategy=SIGNAL_STRATEGY_BELLY;
   else if(StringFind(comment,"A:")>=0 || StringFind(comment,"Anti-Spike:")>=0)
      strategy=SIGNAL_STRATEGY_ANTI_SPIKE;
   else if(StringFind(comment,"P:")>=0 || StringFind(comment,"Spike:")>=0)
      strategy=SIGNAL_STRATEGY_SPIKE;
   string signal_name=comment;
   int separator=StringFind(comment,":");
   if(separator>=0) signal_name=StringSubstr(comment,separator+1);
   double entry=HistoryDealGetDouble(deal_ticket,DEAL_PRICE);
   datetime when=(datetime)HistoryDealGetInteger(deal_ticket,DEAL_TIME);
   ulong order=(ulong)HistoryDealGetInteger(deal_ticket,DEAL_ORDER);
   ulong position_id=(ulong)HistoryDealGetInteger(deal_ticket,DEAL_POSITION_ID);
   double stop=0.0,target=0.0,target1=0.0,target2=0.0;
   if(position_id>0)
     {
      string tp1_key=PositionTargetKey(position_id,"TP1");
      string tp2_key=PositionTargetKey(position_id,"TP2");
      string tp3_key=PositionTargetKey(position_id,"TP3");
      string sl_key=PositionTargetKey(position_id,"SL");
      if(GlobalVariableCheck(tp1_key)) target1=GlobalVariableGet(tp1_key);
      if(GlobalVariableCheck(tp2_key)) target2=GlobalVariableGet(tp2_key);
      if(GlobalVariableCheck(tp3_key)) target=GlobalVariableGet(tp3_key);
      if(GlobalVariableCheck(sl_key)) stop=GlobalVariableGet(sl_key);
     }
   for(int p=PositionsTotal()-1;p>=0;p--)
     {
      ulong ticket=PositionGetTicket(p);
      if(ticket==0 || (ulong)PositionGetInteger(POSITION_IDENTIFIER)!=position_id ||
         (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      if(stop<=0.0) stop=PositionGetDouble(POSITION_SL);
      if(target<=0.0) target=PositionGetDouble(POSITION_TP);
      break;
     }
   ulong line_ticket=order;
   for(int p=PositionsTotal()-1;p>=0;p--)
     {
      ulong ticket=PositionGetTicket(p);
      if(ticket==0 || (ulong)PositionGetInteger(POSITION_IDENTIFIER)!=position_id ||
         (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      line_ticket=ticket;
      break;
     }
   DrawEntryOnSymbolChart(symbol,direction,strategy,signal_name,entry,stop,target,target1,target2,
                          line_ticket,deal_ticket,when);
   string level_key=g_prefix+"ENTRY_"+IntegerToString((long)line_ticket);
   long chart=FindOrOpenSymbolChart(symbol);
   if(chart>0)
     {
      if(target1>0.0 && ObjectFind(chart,level_key+"_TP1")<0)
        {
         ObjectCreate(chart,level_key+"_TP1",OBJ_HLINE,0,0,target1);
         ObjectSetInteger(chart,level_key+"_TP1",OBJPROP_COLOR,clrSeaGreen);
        }
      if(target2>0.0 && ObjectFind(chart,level_key+"_TP2")<0)
        {
         ObjectCreate(chart,level_key+"_TP2",OBJ_HLINE,0,0,target2);
         ObjectSetInteger(chart,level_key+"_TP2",OBJPROP_COLOR,clrMediumSeaGreen);
        }
     }
  }

void RestoreExecutionHistoryMarkers(const string symbol)
  {
   if(!HistorySelect(0,TimeCurrent())) return;
   for(int i=0;i<HistoryDealsTotal();i++)
     {
      ulong deal=HistoryDealGetTicket(i);
      if(deal==0 || HistoryDealGetString(deal,DEAL_SYMBOL)!=symbol ||
         (ulong)HistoryDealGetInteger(deal,DEAL_MAGIC)!=InpMagicNumber ||
         ((ENUM_DEAL_ENTRY)HistoryDealGetInteger(deal,DEAL_ENTRY)!=DEAL_ENTRY_IN &&
          (ENUM_DEAL_ENTRY)HistoryDealGetInteger(deal,DEAL_ENTRY)!=DEAL_ENTRY_INOUT))
         continue;
      DrawExecutionHistoryMarker(deal);
     }
  }

void RestoreAllOpenChartsHistory()
  {
   long chart=ChartFirst();
   while(chart>=0)
     {
      string symbol=ChartSymbol(chart);
      ApplyCleanChart(chart,symbol);
      RestoreExecutionHistoryMarkers(symbol);
      RestoreSpikePredictionMarkers(symbol);
      chart=ChartNext(chart);
     }
  }

int CountConfirmedHistoryEntries()
  {
   if(!HistorySelect(0,TimeCurrent())) return 0;
   int total=0;
   for(int i=0;i<HistoryDealsTotal();i++)
     {
      ulong deal=HistoryDealGetTicket(i);
      if(deal==0 || (ulong)HistoryDealGetInteger(deal,DEAL_MAGIC)!=InpMagicNumber) continue;
      ENUM_DEAL_ENTRY entry=(ENUM_DEAL_ENTRY)HistoryDealGetInteger(deal,DEAL_ENTRY);
      if(entry==DEAL_ENTRY_IN || entry==DEAL_ENTRY_INOUT) total++;
     }
   return total;
  }

void UpdatePositionChartLines(const string symbol,const ulong ticket,const double entry,
                              const double stop,const double target)
  {
   long chart=FindOrOpenSymbolChart(symbol);
   if(chart==0) return;
   string key=g_prefix+"ENTRY_"+IntegerToString((long)ticket);
   string stop_name=key+"_SL";
   string target_name=key+"_TP";
   string be_name=key+"_BE";
   if(ObjectFind(chart,stop_name)>=0) ObjectSetDouble(chart,stop_name,OBJPROP_PRICE,stop);
   if(ObjectFind(chart,target_name)>=0) ObjectSetDouble(chart,target_name,OBJPROP_PRICE,target);
   if(ObjectFind(chart,be_name)>=0) ObjectSetDouble(chart,be_name,OBJPROP_PRICE,entry);
  }

void RestoreLatestExecutionHistory()
  {
   if(!HistorySelect(0,TimeCurrent())) return;
   for(int i=HistoryDealsTotal()-1;i>=0;i--)
     {
      ulong deal=HistoryDealGetTicket(i);
      if(deal==0 || (ulong)HistoryDealGetInteger(deal,DEAL_MAGIC)!=InpMagicNumber) continue;
      ENUM_DEAL_ENTRY entry=(ENUM_DEAL_ENTRY)HistoryDealGetInteger(deal,DEAL_ENTRY);
      if(entry!=DEAL_ENTRY_IN && entry!=DEAL_ENTRY_INOUT) continue;
      string symbol=HistoryDealGetString(deal,DEAL_SYMBOL);
      ENUM_DEAL_TYPE deal_type=(ENUM_DEAL_TYPE)HistoryDealGetInteger(deal,DEAL_TYPE);
      if(deal_type!=DEAL_TYPE_BUY && deal_type!=DEAL_TYPE_SELL) continue;
      string comment=ExecutionCommentFromDeal(deal);
      ENUM_SIGNAL_STRATEGY strategy=SIGNAL_STRATEGY_NONE;
      if(StringFind(comment,"B:")>=0 || StringFind(comment,"Belly:")>=0)
         strategy=SIGNAL_STRATEGY_BELLY;
      else if(StringFind(comment,"A:")>=0 || StringFind(comment,"Anti-Spike:")>=0)
         strategy=SIGNAL_STRATEGY_ANTI_SPIKE;
      else if(StringFind(comment,"P:")>=0 || StringFind(comment,"Spike:")>=0)
         strategy=SIGNAL_STRATEGY_SPIKE;
      string signal_name=comment;
      int separator=StringFind(comment,":");
      if(separator>=0) signal_name=StringSubstr(comment,separator+1);
      ulong position_id=(ulong)HistoryDealGetInteger(deal,DEAL_POSITION_ID);
      g_latest_execution.valid=true;
      g_latest_execution.signal_id=StringFormat("%s|%I64u",symbol,position_id);
      g_latest_execution.symbol=symbol;
      g_latest_execution.timeframe=InpEntryTimeframe;
      g_latest_execution.strategy=strategy;
      g_latest_execution.direction=deal_type==DEAL_TYPE_BUY?BELLY_BUY:BELLY_SELL;
      g_latest_execution.pattern=PATTERN_NONE;
      g_latest_execution.signal_name=signal_name;
      g_latest_execution.order=(ulong)HistoryDealGetInteger(deal,DEAL_ORDER);
      g_latest_execution.deal=deal;
      g_latest_execution.position_id=position_id;
      g_latest_execution.position_ticket=0;
      g_latest_execution.retcode=0;
      g_latest_execution.entry=HistoryDealGetDouble(deal,DEAL_PRICE);
      g_latest_execution.volume=HistoryDealGetDouble(deal,DEAL_VOLUME);
      g_latest_execution.time=(datetime)HistoryDealGetInteger(deal,DEAL_TIME);
      g_latest_execution.signal_bar_time=0;
      string signal_time_key=PositionTargetKey(position_id,"SIGNALTIME");
      if(GlobalVariableCheck(signal_time_key))
         g_latest_execution.signal_bar_time=(datetime)GlobalVariableGet(signal_time_key);
      g_latest_execution.stop=0.0;
      g_latest_execution.target=0.0;
      g_latest_execution.target1=0.0;
      g_latest_execution.target2=0.0;
      g_latest_execution.floating=0.0;
      g_latest_execution.position_open=false;
      g_latest_execution.style=StringFind(comment,"H ")==0?TRADE_STYLE_HOLD:
         (StringFind(comment,"S ")==0 || StringFind(comment,"SCALP ")==0?
          TRADE_STYLE_SCALP:TRADE_STYLE_INTRADAY);
      if(position_id>0)
        {
         string key=PositionTargetKey(position_id,"SL");
         if(GlobalVariableCheck(key)) g_latest_execution.stop=GlobalVariableGet(key);
         key=PositionTargetKey(position_id,"TP1");
         if(GlobalVariableCheck(key)) g_latest_execution.target1=GlobalVariableGet(key);
         key=PositionTargetKey(position_id,"TP2");
         if(GlobalVariableCheck(key)) g_latest_execution.target2=GlobalVariableGet(key);
         key=PositionTargetKey(position_id,"TP3");
         if(GlobalVariableCheck(key)) g_latest_execution.target=GlobalVariableGet(key);
         for(int p=PositionsTotal()-1;p>=0;p--)
           {
            ulong ticket=PositionGetTicket(p);
            if(ticket==0 || (ulong)PositionGetInteger(POSITION_IDENTIFIER)!=position_id ||
               (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
            g_latest_execution.position_ticket=ticket;
            g_latest_execution.entry=PositionGetDouble(POSITION_PRICE_OPEN);
            g_latest_execution.stop=PositionGetDouble(POSITION_SL);
            g_latest_execution.target=PositionGetDouble(POSITION_TP);
            g_latest_execution.volume=PositionGetDouble(POSITION_VOLUME);
            g_latest_execution.floating=PositionGetDouble(POSITION_PROFIT)+
                                        PositionGetDouble(POSITION_SWAP);
            g_latest_execution.position_open=true;
            break;
           }
        }
      g_latest_signal_symbol=symbol;
      g_latest_signal_strategy=strategy;
      g_latest_signal_direction=g_latest_execution.direction;
      g_latest_signal_description=signal_name;
      g_latest_signal_time=g_latest_execution.signal_bar_time;
      g_latest_signal_price=0.0;
      if(g_latest_signal_time>0)
        {
         ENUM_TIMEFRAMES timeframe=g_latest_execution.timeframe>0?
                                   g_latest_execution.timeframe:InpEntryTimeframe;
         int shift=iBarShift(symbol,timeframe,g_latest_signal_time,true);
         if(shift>=1) g_latest_signal_price=iClose(symbol,timeframe,shift);
        }
      return;
     }
  }

bool PlaceSignalTrade(const string symbol,const ENUM_TIMEFRAMES timeframe,
                      const BellySignal &signal,const MqlRates &rates[])
  {
   string reason;
   if(!TradingPermission(symbol,signal.direction,reason)) { g_last_reason=reason; return false; }
   ENUM_TRADE_STYLE trade_style=TradeStyleForSignal(signal);
   if(CountPositionsForStrategy(signal.strategy)>=InpMaximumPositionsPerStrategy)
     {
      g_last_reason="Rejected: maximum positions for strategy reached";
      return false;
     }
   if(trade_style==TRADE_STYLE_SCALP &&
      CountPositionsWithCommentToken("SCALP")>=InpMaximumScalpTrades)
     {
      g_last_reason="Rejected: maximum simultaneous scalp trades reached";
      return false;
     }
   if(trade_style==TRADE_STYLE_HOLD &&
      CountPositionsWithCommentToken("HOLD")>=InpMaximumHoldingTrades)
     {
      g_last_reason="Rejected: maximum holding trades reached";
      return false;
     }
   MqlTick tick;
   if(!SymbolInfoTick(symbol,tick)) { g_last_reason="Rejected: failed to read quote"; return false; }
   double atr=RiskDistanceATR(rates,ArraySize(rates));
   if(atr<=0.0) { g_last_reason="Rejected: insufficient volatility data"; return false; }
   double entry=signal.direction==BELLY_BUY?tick.ask:tick.bid;
   double point=SymbolInfoDouble(symbol,SYMBOL_POINT);
   double stop=signal.direction==BELLY_BUY?entry-2.0*atr:entry+2.0*atr;
   long stops_level=SymbolInfoInteger(symbol,SYMBOL_TRADE_STOPS_LEVEL);
   double min_distance=stops_level*point;
   if(signal.direction==BELLY_BUY)
      stop=MathMin(stop,tick.bid-min_distance);
   else
      stop=MathMax(stop,tick.ask+min_distance);
   stop=NormalizePriceDirectionally(symbol,stop,signal.direction==BELLY_SELL);
   double risk=MathAbs(entry-stop);
   if(risk<=0.0) { g_last_reason="Rejected: invalid stop distance"; return false; }
   double target_multiplier=trade_style==TRADE_STYLE_SCALP?InpScalpTargetMultiplier:
                            (trade_style==TRADE_STYLE_HOLD?InpHoldTargetMultiplier:1.0);
   double rr1=InpTP1RiskReward*target_multiplier;
   double rr2=InpTP2RiskReward*target_multiplier;
   double rr3=MathMax(InpMinimumRiskReward,InpTP3RiskReward*target_multiplier);
   double target1=signal.direction==BELLY_BUY?entry+risk*rr1:entry-risk*rr1;
   double target2=signal.direction==BELLY_BUY?entry+risk*rr2:entry-risk*rr2;
   double target=signal.direction==BELLY_BUY?entry+risk*rr3:entry-risk*rr3;
   BellyZone structural_zones[];
   BuildZones(rates,ArraySize(rates),structural_zones);
   double structural_target=signal.direction==BELLY_BUY?DBL_MAX:-DBL_MAX;
   for(int i=0;i<ArraySize(structural_zones);i++)
     {
      if(!structural_zones[i].active) continue;
      if(signal.direction==BELLY_BUY && structural_zones[i].supply)
        {
         double level=structural_zones[i].lower;
         if(level-entry>=risk*InpMinimumRiskReward && level>target2 &&
            level<structural_target)
            structural_target=level;
        }
      if(signal.direction==BELLY_SELL && !structural_zones[i].supply)
        {
         double level=structural_zones[i].upper;
         if(entry-level>=risk*InpMinimumRiskReward && level<target2 &&
            level>structural_target)
            structural_target=level;
        }
     }
   if(signal.direction==BELLY_BUY && structural_target<DBL_MAX) target=structural_target;
   if(signal.direction==BELLY_SELL && structural_target>-DBL_MAX) target=structural_target;
   target1=NormalizePriceDirectionally(symbol,target1,signal.direction==BELLY_BUY);
   target2=NormalizePriceDirectionally(symbol,target2,signal.direction==BELLY_BUY);
   target=NormalizePriceDirectionally(symbol,target,signal.direction==BELLY_BUY);
   long freeze_level=SymbolInfoInteger(symbol,SYMBOL_TRADE_FREEZE_LEVEL);
   double min_stop_distance=MathMax(stops_level*point,freeze_level*point);
   if((signal.direction==BELLY_BUY && (tick.bid-stop<min_stop_distance ||
                                       target-tick.ask<min_stop_distance)) ||
      (signal.direction==BELLY_SELL && (stop-tick.ask<min_stop_distance ||
                                        tick.bid-target<min_stop_distance)))
     {
      g_last_reason="Rejected: stop-loss or take-profit violates broker stop/freeze distance";
      return false;
     }
   string volume_reason;
   double volume=CalculateVolume(symbol,signal.direction,entry,stop,signal.strategy,volume_reason);
   if(volume<=0.0) { g_last_reason="Rejected: "+volume_reason; return false; }
   double proposed_risk=0.0;
   ENUM_ORDER_TYPE order_type=signal.direction==BELLY_BUY?ORDER_TYPE_BUY:ORDER_TYPE_SELL;
   if(!OrderCalcProfit(order_type,symbol,volume,entry,stop,proposed_risk))
     {
      g_last_reason="Rejected: unable to calculate proposed order risk";
      return false;
     }
   proposed_risk=MathAbs(proposed_risk);
   double equity=AccountInfoDouble(ACCOUNT_EQUITY);
   if(CurrentOpenRiskMoney()+proposed_risk>equity*InpMaximumAccountRiskPercent/100.0)
     {
      g_last_reason="Rejected: maximum total account risk would be exceeded";
      return false;
     }
   double required_margin=0.0;
   if(!OrderCalcMargin(order_type,symbol,volume,entry,required_margin))
     {
      g_last_reason=StringFormat("Rejected: margin calculation failed (%d)",GetLastError());
      return false;
     }
   if(required_margin>AccountInfoDouble(ACCOUNT_MARGIN_FREE))
     {
      g_last_reason=StringFormat("Rejected: insufficient free margin (need %.2f, have %.2f)",
                                 required_margin,AccountInfoDouble(ACCOUNT_MARGIN_FREE));
      return false;
     }
   int correlated_positions=0;
   double correlated_risk=CorrelatedOpenRiskMoney(symbol,correlated_positions);
   if(correlated_risk+proposed_risk>equity*InpMaximumCorrelatedRiskPercent/100.0)
     {
      g_last_reason="Rejected: maximum correlated exposure would be exceeded";
      return false;
     }
   g_trade.SetExpertMagicNumber(InpMagicNumber);
   g_trade.SetDeviationInPoints(InpDeviationPoints);
   if(!SetSymbolFilling(symbol))
     {
      g_last_reason="Rejected: could not determine symbol order filling policy";
      return false;
     }
   string style_code=trade_style==TRADE_STYLE_SCALP?"S":
                     (trade_style==TRADE_STYLE_HOLD?"H":"I");
   string strategy_code=signal.strategy==SIGNAL_STRATEGY_BELLY?"B:":
                        (signal.strategy==SIGNAL_STRATEGY_SPIKE?"P:":"A:");
   string order_comment=style_code+" "+strategy_code+SignalName(signal);
   string signal_event_id=StringFormat("%s|%d|%d|%d|%I64d",symbol,(int)timeframe,
      (int)signal.strategy,(int)signal.direction,(long)signal.bar_time);
   SendTradeEventNotification(signal_event_id+"_ORDER_SUBMISSION",
      "SNIPER GURU FX - ORDER SUBMITTED",
      StringFormat("Symbol: %s\nDirection: %s\nStrategy: %s\nSignal: %s\n"
                   "Requested volume: %s\nStatus: broker execution pending",
         symbol,signal.direction==BELLY_BUY?"BUY":"SELL",StrategyName(signal.strategy),
         SignalName(signal),DoubleToString(volume,8)));
   bool sent=signal.direction==BELLY_BUY ?
             g_trade.Buy(volume,symbol,0.0,stop,target,
                         order_comment) :
             g_trade.Sell(volume,symbol,0.0,stop,target,
                          order_comment);
   if(!sent || !TradeRequestSucceeded())
     {
      g_last_reason=StringFormat("Order rejected: %s (%u: %s)",RetcodeExplanation(g_trade.ResultRetcode()),
                                 g_trade.ResultRetcode(),g_trade.ResultRetcodeDescription());
      Print(g_last_reason," symbol=",symbol," strategy=",StrategyName(signal.strategy),
            " volume=",DoubleToString(volume,4)," entry=",DoubleToString(entry,(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS)),
            " sl=",DoubleToString(stop,(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS)),
            " tp=",DoubleToString(target,(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS)));
      return false;
     }
   ulong deal=g_trade.ResultDeal();
   if(deal==0 || !HistoryDealSelect(deal))
     {
      g_last_reason=StringFormat("Execution not confirmed: successful request returned no readable deal (order %I64u, retcode %u)",
                                 g_trade.ResultOrder(),g_trade.ResultRetcode());
      Print(g_last_reason," symbol=",symbol);
      return false;
     }
   ENUM_DEAL_ENTRY confirmed_entry=(ENUM_DEAL_ENTRY)HistoryDealGetInteger(deal,DEAL_ENTRY);
   ENUM_DEAL_TYPE confirmed_type=(ENUM_DEAL_TYPE)HistoryDealGetInteger(deal,DEAL_TYPE);
   double confirmed_volume=HistoryDealGetDouble(deal,DEAL_VOLUME);
   if((confirmed_entry!=DEAL_ENTRY_IN && confirmed_entry!=DEAL_ENTRY_INOUT) ||
      HistoryDealGetString(deal,DEAL_SYMBOL)!=symbol ||
      (ulong)HistoryDealGetInteger(deal,DEAL_MAGIC)!=InpMagicNumber ||
      confirmed_volume<=0.0 ||
      (signal.direction==BELLY_BUY && confirmed_type!=DEAL_TYPE_BUY) ||
      (signal.direction==BELLY_SELL && confirmed_type!=DEAL_TYPE_SELL))
     {
      g_last_reason=StringFormat("Execution not confirmed: deal %I64u does not match the requested entry",deal);
      Print(g_last_reason," symbol=",symbol);
      return false;
     }
   g_last_reason=StringFormat("%s opened: %s %s, volume %.4f, strength %d, order %I64u, deal %I64u",
                              signal.direction==BELLY_BUY?"Buy":"Sell",SignalName(signal),
                              StrategyName(signal.strategy),g_trade.ResultVolume(),signal.strength,
                              g_trade.ResultOrder(),g_trade.ResultDeal());
   double filled_price=HistoryDealGetDouble(deal,DEAL_PRICE);
   double filled_volume=confirmed_volume;
   datetime execution_time=TimeCurrent();
   ulong position_id=0;
   if(deal>0 && HistoryDealSelect(deal))
     {
      position_id=(ulong)HistoryDealGetInteger(deal,DEAL_POSITION_ID);
      double deal_price=HistoryDealGetDouble(deal,DEAL_PRICE);
      double deal_volume=HistoryDealGetDouble(deal,DEAL_VOLUME);
      datetime deal_time=(datetime)HistoryDealGetInteger(deal,DEAL_TIME);
      if(deal_price>0.0) filled_price=deal_price;
      if(deal_volume>0.0) filled_volume=deal_volume;
      if(deal_time>0) execution_time=deal_time;
     }
   g_latest_execution.valid=true;
   g_latest_execution.signal_id=signal_event_id;
   g_latest_execution.symbol=symbol;
   g_latest_execution.timeframe=timeframe;
   g_latest_execution.strategy=signal.strategy;
   g_latest_execution.direction=signal.direction;
   g_latest_execution.pattern=signal.pattern;
   g_latest_execution.signal_name=SignalName(signal);
   g_latest_execution.order=g_trade.ResultOrder();
   g_latest_execution.deal=deal;
   g_latest_execution.position_id=position_id;
   g_latest_execution.position_ticket=0;
   g_latest_execution.retcode=g_trade.ResultRetcode();
   g_latest_execution.entry=filled_price;
   g_latest_execution.stop=stop;
   g_latest_execution.target=target;
   g_latest_execution.target1=target1;
   g_latest_execution.target2=target2;
   g_latest_execution.volume=filled_volume;
   g_latest_execution.floating=0.0;
   g_latest_execution.time=execution_time;
   g_latest_execution.signal_bar_time=signal.bar_time;
   g_latest_execution.position_open=true;
   g_latest_execution.style=trade_style;
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || PositionGetString(POSITION_SYMBOL)!=symbol ||
         (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      if(position_id>0 && (ulong)PositionGetInteger(POSITION_IDENTIFIER)!=position_id) continue;
      g_latest_execution.position_ticket=ticket;
      g_latest_execution.stop=PositionGetDouble(POSITION_SL);
      g_latest_execution.target=PositionGetDouble(POSITION_TP);
      g_latest_execution.volume=PositionGetDouble(POSITION_VOLUME);
      break;
     }
   if(g_latest_execution.entry<=0.0 || g_latest_execution.volume<=0.0)
     {
      g_last_reason+="; broker confirmed execution but actual fill details are unavailable";
      Print(g_last_reason," symbol=",symbol," order=",g_trade.ResultOrder(),
            " deal=",deal);
      return true;
     }
   filled_price=g_latest_execution.entry;
   filled_volume=g_latest_execution.volume;
   double filled_risk=MathAbs(filled_price-g_latest_execution.stop);
   if(filled_risk>0.0)
     {
      target1=signal.direction==BELLY_BUY?filled_price+filled_risk*rr1:
                                           filled_price-filled_risk*rr1;
      target2=signal.direction==BELLY_BUY?filled_price+filled_risk*rr2:
                                           filled_price-filled_risk*rr2;
      target1=NormalizePriceDirectionally(symbol,target1,signal.direction==BELLY_BUY);
      target2=NormalizePriceDirectionally(symbol,target2,signal.direction==BELLY_BUY);
     }
   target=g_latest_execution.target;
   g_latest_execution.target1=target1;
   g_latest_execution.target2=target2;
   if(position_id>0)
     {
      GlobalVariableSet(InitialRiskKey(position_id),filled_risk>0.0?filled_risk:risk);
      GlobalVariableSet(PositionTargetKey(position_id,"TP1"),target1);
      GlobalVariableSet(PositionTargetKey(position_id,"TP2"),target2);
      GlobalVariableSet(PositionTargetKey(position_id,"TP3"),target);
      GlobalVariableSet(PositionTargetKey(position_id,"SL"),g_latest_execution.stop);
      GlobalVariableSet(PositionTargetKey(position_id,"ENTRY"),filled_price);
      GlobalVariableSet(PositionTargetKey(position_id,"VOLUME"),filled_volume);
      GlobalVariableSet(PositionTargetKey(position_id,"STYLE"),(double)trade_style);
     }
   if(position_id>0)
      GlobalVariableSet(PositionTargetKey(position_id,"SIGNALTIME"),(double)signal.bar_time);
   Print(g_last_reason," symbol=",symbol," retcode=",g_trade.ResultRetcode(),
         " ",g_trade.ResultRetcodeDescription());
   DrawEntryOnSymbolChart(symbol,signal.direction,signal.strategy,SignalName(signal),
      filled_price,g_latest_execution.stop,g_latest_execution.target,target1,target2,
      g_latest_execution.position_ticket>0?g_latest_execution.position_ticket:
         (ulong)g_trade.ResultOrder(),deal,execution_time);
   int digits=(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS);
   string direction=signal.direction==BELLY_BUY?"BUY":"SELL";
   string notice=StringFormat("Symbol: %s\nDirection: %s\nStrategy: %s\nSignal: %s\n"
      "Trade Type: %s\nEntry: %s\nSL: %s\nTP1: %s\nTP2: %s\nTP3: %s\n"
      "Volume: %s\nTicket: %I64u\nExecution Time: %s",
      symbol,direction,StrategyName(signal.strategy),SignalName(signal),TradeStyleName(trade_style),
      DoubleToString(g_latest_execution.entry,digits),DoubleToString(g_latest_execution.stop,digits),
      DoubleToString(target1,digits),DoubleToString(target2,digits),
      DoubleToString(target,digits),DoubleToString(filled_volume,8),
      position_id>0?position_id:deal,TimeToString(execution_time,TIME_DATE|TIME_SECONDS));
   string execution_subject=signal.strategy==SIGNAL_STRATEGY_SPIKE?
      "SNIPER GURU FX - SPIKE TRADE EXECUTED":
      (signal.strategy==SIGNAL_STRATEGY_ANTI_SPIKE?
       "SNIPER GURU FX - ANTI-SPIKE TRADE EXECUTED":
       "SNIPER GURU FX - "+direction+" EXECUTED");
   SendTradeEventNotification(g_latest_execution.signal_id,execution_subject,notice);
   return true;
  }

bool ClosePositionVolume(const ulong ticket,const double close_volume,const string comment)
  {
   if(!PositionSelectByTicket(ticket)) return false;
   string symbol=PositionGetString(POSITION_SYMBOL);
   ENUM_POSITION_TYPE type=(ENUM_POSITION_TYPE)PositionGetInteger(POSITION_TYPE);
   double current_volume=PositionGetDouble(POSITION_VOLUME);
   double volume=NormalizeVolume(symbol,close_volume);
   double minimum=SymbolInfoDouble(symbol,SYMBOL_VOLUME_MIN);
   if(volume<minimum || volume>=current_volume) return false;
   bool sent=false;
   if(AccountInfoInteger(ACCOUNT_MARGIN_MODE)==ACCOUNT_MARGIN_MODE_RETAIL_HEDGING)
      sent=g_trade.PositionClosePartial(ticket,volume);
   else
      sent=type==POSITION_TYPE_BUY?g_trade.Sell(volume,symbol,0.0,0.0,0.0,comment):
                                   g_trade.Buy(volume,symbol,0.0,0.0,0.0,comment);
   if(!sent || !TradeRequestSucceeded() || g_trade.ResultDeal()==0)
     {
      Print("Partial close failed for ",symbol," ticket ",ticket,
            " retcode ",g_trade.ResultRetcode(),": ",g_trade.ResultRetcodeDescription());
      return false;
     }
   ulong close_deal=g_trade.ResultDeal();
   if(!HistoryDealSelect(close_deal) ||
      HistoryDealGetString(close_deal,DEAL_SYMBOL)!=symbol ||
      (ulong)HistoryDealGetInteger(close_deal,DEAL_MAGIC)!=InpMagicNumber ||
      ((ENUM_DEAL_ENTRY)HistoryDealGetInteger(close_deal,DEAL_ENTRY)!=DEAL_ENTRY_OUT &&
       (ENUM_DEAL_ENTRY)HistoryDealGetInteger(close_deal,DEAL_ENTRY)!=DEAL_ENTRY_OUT_BY) ||
      HistoryDealGetDouble(close_deal,DEAL_VOLUME)<=0.0)
     {
      Print("Partial close result could not be verified for ",symbol," ticket ",ticket,
            " deal ",close_deal);
      return false;
     }
   return true;
  }

bool CloseAtTarget(const ulong ticket,const ulong position_id,const string symbol,
                   const ENUM_POSITION_TYPE type,const double current,
                   const double target,const double allocation,const string stage,
                   const bool close_position)
  {
   if(!PositionSelectByTicket(ticket)) return false;
   if(target<=0.0) return false;
   bool reached=type==POSITION_TYPE_BUY?current>=target:current<=target;
   if(!reached) return false;
   string reached_key=PositionTargetKey(position_id,stage+"_REACHED");
   if(!GlobalVariableCheck(reached_key))
     {
      GlobalVariableSet(reached_key,(double)TimeCurrent());
      int digits=(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS);
      string body=StringFormat("Symbol: %s\nTarget: %s\nPrice: %s\nPosition: %I64u",
         symbol,stage,DoubleToString(target,digits),position_id);
      SendTradeEventNotification(StringFormat("%I64u_%s",position_id,stage),
                                 "SNIPER GURU FX - "+stage+" REACHED",body,true);
     }
   string done_key=PositionTargetKey(position_id,stage+"_DONE");
   if(GlobalVariableCheck(done_key) || !close_position) return true;
   string original_volume_key=PositionTargetKey(position_id,"VOLUME");
   double original_volume=GlobalVariableCheck(original_volume_key)?
                         GlobalVariableGet(original_volume_key):PositionGetDouble(POSITION_VOLUME);
   double close_volume=NormalizeVolume(symbol,original_volume*allocation/100.0);
   double current_volume=PositionGetDouble(POSITION_VOLUME);
   double minimum=SymbolInfoDouble(symbol,SYMBOL_VOLUME_MIN);
   if(close_volume<minimum || close_volume>=current_volume)
     {
      GlobalVariableSet(done_key,(double)TimeCurrent());
      Print(stage," partial close skipped for ",symbol,
            ": allocation is incompatible with remaining broker volume");
      return true;
     }
   if(!ClosePositionVolume(ticket,close_volume,stage+" partial close")) return false;
   GlobalVariableSet(done_key,(double)TimeCurrent());
   return true;
  }

long SymbolHash(const string symbol)
  {
   ulong hash=1469598103934665603;
   for(int i=0;i<StringLen(symbol);i++)
     {
      hash^=(ulong)StringGetCharacter(symbol,i);
      hash*=1099511628211;
     }
   return (long)(hash&0x7FFFFFFFFFFFFFFF);
  }

string SpikePredictionRecordKey(const string symbol,const ENUM_TIMEFRAMES timeframe,
                                const datetime when,const ENUM_SPIKE_STATE state)
  {
   string identity=symbol+"|"+IntegerToString((int)timeframe)+"|"+
      IntegerToString((long)when)+"|"+IntegerToString((int)state);
   string owner=IntegerToString((long)AccountInfoInteger(ACCOUNT_LOGIN))+"|"+
                 IntegerToString((long)InpMagicNumber);
   return "SGXP2_"+IntegerToString(SymbolHash(owner))+"_"+
          IntegerToString(SymbolHash(identity));
  }

void DrawSpikePredictionMarker(const long chart,const string symbol,
                               const ENUM_TIMEFRAMES timeframe,const datetime when,
                               const double price,const int score,
                               const ENUM_SPIKE_STATE state)
  {
   if(chart<=0 || when<=0 || price<=0.0) return;
   string marker=(score>=InpPredictiveSpikeArrowScore?g_prefix+"PRED_":g_prefix+"SPIKE_")+
      IntegerToString((int)timeframe)+"_"+IntegerToString((long)when);
   if(ObjectFind(chart,marker)>=0) return;
   if(!ObjectCreate(chart,marker,OBJ_ARROW,0,when,price))
     {
      Print("Unable to draw spike prediction marker for ",symbol,
            " error ",GetLastError());
      return;
     }
   color marker_color=state==SPIKE_STATE_CONFIRMED?clrDodgerBlue:
      (state==SPIKE_STATE_DEVELOPING?clrDarkOrange:
       (state==SPIKE_STATE_EXHAUSTED?clrViolet:
        (state==SPIKE_STATE_INVALIDATED?clrTomato:
         (state==SPIKE_STATE_EXPIRED?clrSilver:clrGold))));
   if(HasToken(symbol,"BOOM"))
     {
      ObjectSetInteger(chart,marker,OBJPROP_ARROWCODE,233);
      ObjectSetInteger(chart,marker,OBJPROP_COLOR,clrLimeGreen);
      ObjectSetInteger(chart,marker,OBJPROP_WIDTH,4);
     }
   else if(HasToken(symbol,"CRASH"))
     {
      ObjectSetInteger(chart,marker,OBJPROP_ARROWCODE,234);
      ObjectSetInteger(chart,marker,OBJPROP_COLOR,clrRed);
      ObjectSetInteger(chart,marker,OBJPROP_WIDTH,4);
     }
   else
     {
      ObjectSetInteger(chart,marker,OBJPROP_ARROWCODE,159);
      ObjectSetInteger(chart,marker,OBJPROP_COLOR,marker_color);
      ObjectSetInteger(chart,marker,OBJPROP_WIDTH,2);
     }
   ObjectSetString(chart,marker,OBJPROP_TOOLTIP,"");
  }

bool PredictiveConfluence(const string symbol,const double current_price,
                          const double current_range,const double atr,
                          const ENUM_BELLY_DIRECTION direction)
  {
   if(direction==BELLY_NONE || atr<=0.0 ||
      current_range>=atr*InpSpikeRangeATR) return false;
   MqlRates rates[];
   int requested=MathMax(InpZoneLookbackBars+InpPivotLeftRight+20,80);
   if(!LoadRates(symbol,PERIOD_M1,requested,rates)) return false;
   if(MarketStructureBiasAt(rates,ArraySize(rates),1)!=direction) return false;
   int fast=iMA(symbol,PERIOD_M1,9,0,MODE_EMA,PRICE_CLOSE);
   int mid=iMA(symbol,PERIOD_M1,21,0,MODE_EMA,PRICE_CLOSE);
   int slow=iMA(symbol,PERIOD_M1,50,0,MODE_EMA,PRICE_CLOSE);
   if(fast==INVALID_HANDLE || mid==INVALID_HANDLE || slow==INVALID_HANDLE)
     {
      if(fast!=INVALID_HANDLE) IndicatorRelease(fast);
      if(mid!=INVALID_HANDLE) IndicatorRelease(mid);
      if(slow!=INVALID_HANDLE) IndicatorRelease(slow);
      return false;
     }
   double fast_value[],mid_value[],slow_value[];
   ArraySetAsSeries(fast_value,true);
   ArraySetAsSeries(mid_value,true);
   ArraySetAsSeries(slow_value,true);
   bool copied=CopyBuffer(fast,0,1,1,fast_value)==1 &&
      CopyBuffer(mid,0,1,1,mid_value)==1 &&
      CopyBuffer(slow,0,1,1,slow_value)==1;
   IndicatorRelease(fast);
   IndicatorRelease(mid);
   IndicatorRelease(slow);
   if(!copied) return false;
   bool aligned=direction==BELLY_BUY?
      fast_value[0]>mid_value[0] && mid_value[0]>slow_value[0]:
      fast_value[0]<mid_value[0] && mid_value[0]<slow_value[0];
   if(!aligned) return false;
   BellyZone zones[];
   BuildZones(rates,ArraySize(rates),zones);
   double max_distance=atr*0.5;
   for(int zone=0;zone<ArraySize(zones);zone++)
     {
      if(!zones[zone].active ||
         (direction==BELLY_BUY && zones[zone].supply) ||
         (direction==BELLY_SELL && !zones[zone].supply)) continue;
      double distance=current_price<zones[zone].lower?
         zones[zone].lower-current_price:
         (current_price>zones[zone].upper?
          current_price-zones[zone].upper:0.0);
      if(distance<=max_distance) return true;
     }
   return false;
  }

void RecordSpikePrediction(const string symbol,const ENUM_TIMEFRAMES timeframe,
                           const datetime when,const double price,const int score,
                           const ENUM_SPIKE_STATE state)
  {
   string base=SpikePredictionRecordKey(symbol,timeframe,when,state);
   GlobalVariableSet(base+"_SY",(double)SymbolHash(symbol));
   GlobalVariableSet(base+"_TM",(double)when);
   GlobalVariableSet(base+"_PR",price);
   GlobalVariableSet(base+"_SC",(double)score);
   GlobalVariableSet(base+"_TF",(double)timeframe);
   GlobalVariableSet(base+"_ST",(double)state);
  }

void RestoreSpikePredictionMarkers(const string symbol)
  {
   long chart=ChartFirst();
   while(chart>=0 && ChartSymbol(chart)!=symbol) chart=ChartNext(chart);
   if(chart<0) return;
   string owner=IntegerToString((long)AccountInfoInteger(ACCOUNT_LOGIN))+"|"+
                 IntegerToString((long)InpMagicNumber);
   string prefix="SGXP2_"+IntegerToString(SymbolHash(owner))+"_";
   for(int i=GlobalVariablesTotal()-1;i>=0;i--)
     {
      string name=GlobalVariableName(i);
      if(      StringFind(name,prefix)!=0 || StringLen(name)<3 ||
         StringSubstr(name,StringLen(name)-3)!="_SY") continue;
      if((long)GlobalVariableGet(name)!=SymbolHash(symbol)) continue;
      string base=StringSubstr(name,0,StringLen(name)-3);
      string time_key=base+"_TM",price_key=base+"_PR",score_key=base+"_SC";
      string timeframe_key=base+"_TF",state_key=base+"_ST";
      if(!GlobalVariableCheck(time_key) || !GlobalVariableCheck(price_key) ||
         !GlobalVariableCheck(score_key) || !GlobalVariableCheck(timeframe_key) ||
         !GlobalVariableCheck(state_key)) continue;
      datetime when=(datetime)GlobalVariableGet(time_key);
      int prediction_score=(int)GlobalVariableGet(score_key);
      ENUM_SPIKE_STATE prediction_state=(ENUM_SPIKE_STATE)(int)
         GlobalVariableGet(state_key);
      if(when<=0 || prediction_score<InpPredictiveSpikeArrowScore) continue;
      if(prediction_state!=SPIKE_STATE_CONFIRMED) continue;
      DrawSpikePredictionMarker(chart,symbol,
         (ENUM_TIMEFRAMES)(int)GlobalVariableGet(timeframe_key),when,
         GlobalVariableGet(price_key),prediction_score,
         prediction_state);
     }
   ChartRedraw(chart);
  }

void ManagePositions()
  {
   if(!InpAutoTrading || InpVisualOnly) return;
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      string symbol=PositionGetString(POSITION_SYMBOL);
      ENUM_POSITION_TYPE type=(ENUM_POSITION_TYPE)PositionGetInteger(POSITION_TYPE);
      string position_comment=PositionGetString(POSITION_COMMENT);
      double entry=PositionGetDouble(POSITION_PRICE_OPEN);
      double sl=PositionGetDouble(POSITION_SL);
      double tp=PositionGetDouble(POSITION_TP);
      double volume=PositionGetDouble(POSITION_VOLUME);
      MqlTick tick;
      if(!SymbolInfoTick(symbol,tick)) continue;
      double current=type==POSITION_TYPE_BUY?tick.bid:tick.ask;
      ulong position_id=(ulong)PositionGetInteger(POSITION_IDENTIFIER);
      string risk_key=InitialRiskKey(position_id);
      double initial_risk=GlobalVariableCheck(risk_key)?GlobalVariableGet(risk_key):MathAbs(entry-sl);
      if(initial_risk>0.0 && !GlobalVariableCheck(risk_key)) GlobalVariableSet(risk_key,initial_risk);
      if(initial_risk<=0.0) continue;
      double reward=type==POSITION_TYPE_BUY?current-entry:entry-current;
      double style_value=GlobalVariableCheck(PositionTargetKey(position_id,"STYLE"))?
                         GlobalVariableGet(PositionTargetKey(position_id,"STYLE")):
                         (StringFind(position_comment,"H ")==0?(double)TRADE_STYLE_HOLD:
                          (StringFind(position_comment,"S ")==0?(double)TRADE_STYLE_SCALP:
                           (double)TRADE_STYLE_INTRADAY));
      ENUM_TRADE_STYLE trade_style=(ENUM_TRADE_STYLE)(int)style_value;
      double target_multiplier=trade_style==TRADE_STYLE_SCALP?InpScalpTargetMultiplier:
                               (trade_style==TRADE_STYLE_HOLD?InpHoldTargetMultiplier:1.0);
      double target1=GlobalVariableCheck(PositionTargetKey(position_id,"TP1"))?
                     GlobalVariableGet(PositionTargetKey(position_id,"TP1")):
                     (type==POSITION_TYPE_BUY?entry+initial_risk*InpTP1RiskReward*target_multiplier:
                                              entry-initial_risk*InpTP1RiskReward*target_multiplier);
      double target2=GlobalVariableCheck(PositionTargetKey(position_id,"TP2"))?
                     GlobalVariableGet(PositionTargetKey(position_id,"TP2")):
                     (type==POSITION_TYPE_BUY?entry+initial_risk*InpTP2RiskReward*target_multiplier:
                                              entry-initial_risk*InpTP2RiskReward*target_multiplier);
      double target3=GlobalVariableCheck(PositionTargetKey(position_id,"TP3"))?
                     GlobalVariableGet(PositionTargetKey(position_id,"TP3")):tp;
      if(target3<=0.0)
         target3=type==POSITION_TYPE_BUY?
                 entry+initial_risk*MathMax(InpMinimumRiskReward,
                                             InpTP3RiskReward*target_multiplier):
                 entry-initial_risk*MathMax(InpMinimumRiskReward,
                                             InpTP3RiskReward*target_multiplier);
      if(!GlobalVariableCheck(PositionTargetKey(position_id,"TP1")))
         GlobalVariableSet(PositionTargetKey(position_id,"TP1"),target1);
      if(!GlobalVariableCheck(PositionTargetKey(position_id,"TP2")))
         GlobalVariableSet(PositionTargetKey(position_id,"TP2"),target2);
      if(!GlobalVariableCheck(PositionTargetKey(position_id,"TP3")))
         GlobalVariableSet(PositionTargetKey(position_id,"TP3"),target3);
      if(!GlobalVariableCheck(PositionTargetKey(position_id,"VOLUME")))
         GlobalVariableSet(PositionTargetKey(position_id,"VOLUME"),volume);
      if(!GlobalVariableCheck(PositionTargetKey(position_id,"STYLE")))
         GlobalVariableSet(PositionTargetKey(position_id,"STYLE"),style_value);
      CloseAtTarget(ticket,position_id,symbol,type,current,target1,
                    InpTP1AllocationPercent,"TP1",InpEnableTP1PartialClose);
      if(!PositionSelectByTicket(ticket)) continue;
      CloseAtTarget(ticket,position_id,symbol,type,current,target2,
                    InpTP2AllocationPercent,"TP2",InpEnableTP2PartialClose);
      if(!PositionSelectByTicket(ticket)) continue;
      double new_sl=sl;
      bool modify=false;
      bool tp1_reached=type==POSITION_TYPE_BUY?current>=target1:current<=target1;
      if(InpEnableBreakEven &&
         (tp1_reached || reward>=initial_risk*InpBreakEvenAtR))
        {
         double be=NormalizeToTick(symbol,entry);
         if((type==POSITION_TYPE_BUY && (sl<be || sl==0.0)) ||
            (type==POSITION_TYPE_SELL && (sl>be || sl==0.0)))
           { new_sl=be; modify=true; }
        }
      if(InpEnableTrailingStop && reward>0.0 && trade_style!=TRADE_STYLE_SCALP)
        {
         MqlRates atr_rates[];
         double atr=0.0;
         if(LoadRates(symbol,InpEntryTimeframe,20,atr_rates))
            atr=MeanTrueRange(atr_rates,1,14);
         if(atr>0.0)
           {
            double trail_multiplier=trade_style==TRADE_STYLE_HOLD?
                                    InpTrailingATRMultiplier*1.5:InpTrailingATRMultiplier;
            double trail=type==POSITION_TYPE_BUY?current-atr*trail_multiplier:
                                                   current+atr*trail_multiplier;
            trail=NormalizeToTick(symbol,trail);
            if((type==POSITION_TYPE_BUY && trail>new_sl && trail<current) ||
               (type==POSITION_TYPE_SELL && (new_sl==0.0 || (trail<new_sl && trail>current))))
              { new_sl=trail; modify=true; }
           }
        }
      if(modify && new_sl>0.0)
        {
         long stops=SymbolInfoInteger(symbol,SYMBOL_TRADE_STOPS_LEVEL);
         long freeze=SymbolInfoInteger(symbol,SYMBOL_TRADE_FREEZE_LEVEL);
         double point=SymbolInfoDouble(symbol,SYMBOL_POINT);
         double tick_size=SymbolInfoDouble(symbol,SYMBOL_TRADE_TICK_SIZE);
         double minimum_distance=MathMax(MathMax(stops,freeze)*point,MathMax(point,tick_size));
         if(type==POSITION_TYPE_BUY && new_sl>=tick.bid-minimum_distance)
            new_sl=NormalizeToTick(symbol,tick.bid-minimum_distance);
         if(type==POSITION_TYPE_SELL && new_sl<=tick.ask+minimum_distance)
            new_sl=NormalizeToTick(symbol,tick.ask+minimum_distance);
         if(!g_trade.PositionModify(ticket,new_sl,tp) || !TradeRequestSucceeded())
          Print("Stop update failed for ",symbol," ticket ",ticket,
                " retcode ",g_trade.ResultRetcode(),": ",
                g_trade.ResultRetcodeDescription());
         else if(InpEnableStopNotifications)
           {
            bool breakeven=MathAbs(new_sl-entry)<=SymbolInfoDouble(symbol,SYMBOL_POINT);
            int digits=(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS);
            SendTradeEventNotification(StringFormat("%I64u_SL_%s",position_id,
               DoubleToString(new_sl,digits)),
               breakeven?"SNIPER GURU FX - BREAKEVEN ACTIVATED":
                         "SNIPER GURU FX - STOP UPDATED",
               StringFormat("Symbol: %s\nPosition: %I64u\nStop: %s%s",
                  symbol,position_id,DoubleToString(new_sl,digits),
                  trade_style==TRADE_STYLE_HOLD?"\nTrade Type: HOLD":
                  (trade_style==TRADE_STYLE_SCALP?"\nTrade Type: SCALP":"\nTrade Type: INTRADAY")));
           }
        }
      if(PositionSelectByTicket(ticket))
         UpdatePositionChartLines(symbol,ticket,entry,PositionGetDouble(POSITION_SL),
                                  PositionGetDouble(POSITION_TP));
     }
  }

bool RunBasicSanityChecks()
  {
   MqlRates bars[];
   ArrayResize(bars,5);
   for(int i=0;i<5;i++) { bars[i].open=1.0; bars[i].close=1.0; bars[i].high=1.01; bars[i].low=0.99; }
   bars[3].open=1.010; bars[3].close=1.000; bars[3].high=1.011; bars[3].low=0.999;
   bars[2].open=1.002; bars[2].close=1.008; bars[2].high=1.009; bars[2].low=1.001;
   if(!Bull(bars[2]) || !Bear(bars[3])) return false;
   bars[2].open=1.000; bars[2].close=1.012;
   if(!(bars[2].close>bars[3].open)) return false;
   bars[2].open=1.005; bars[2].close=1.0051; bars[2].high=1.006; bars[2].low=1.004;
   if(!Doji(bars[2])) return false;
   bars[2].open=1.004; bars[2].close=1.008; bars[2].high=1.009; bars[2].low=1.003;
   if(Doji(bars[2])) return false;
   return true;
  }

string DirectionText(const ENUM_BELLY_DIRECTION direction)
  {
   if(direction==BELLY_BUY) return "Bullish";
   if(direction==BELLY_SELL) return "Bearish";
   return "Neutral";
  }

string SignalSuccessKey(const TradeCandidate &candidate)
  {
   string identity=candidate.symbol+"|"+
                   IntegerToString((int)candidate.timeframe)+"|"+
                   IntegerToString((int)candidate.signal.strategy)+"|"+
                   IntegerToString((int)candidate.signal.direction)+"|"+
                   IntegerToString((long)candidate.signal.bar_time);
   return "SGFX_DONE_"+IntegerToString((long)AccountInfoInteger(ACCOUNT_LOGIN))+"_"+
          IntegerToString((long)InpMagicNumber)+"_"+IntegerToString(SymbolHash(identity));
  }

bool SameCandidate(const TradeCandidate &left,const TradeCandidate &right)
  {
   return left.symbol==right.symbol &&
          left.timeframe==right.timeframe &&
          left.signal.strategy==right.signal.strategy &&
          left.signal.direction==right.signal.direction &&
          left.signal.bar_time==right.signal.bar_time;
  }

void CopyCandidate(TradeCandidate &destination,const TradeCandidate &source)
  {
   destination.symbol=source.symbol;
   destination.score=source.score;
   destination.timeframe=source.timeframe;
   destination.signal.direction=source.signal.direction;
   destination.signal.pattern=source.signal.pattern;
   destination.signal.bar_time=source.signal.bar_time;
   destination.signal.strength=source.signal.strength;
   destination.signal.zone_index=source.signal.zone_index;
   destination.signal.strategy=source.signal.strategy;
   destination.zone.supply=source.zone.supply;
   destination.zone.lower=source.zone.lower;
   destination.zone.upper=source.zone.upper;
   destination.zone.origin=source.zone.origin;
   destination.zone.strength=source.zone.strength;
   destination.zone.fresh=source.zone.fresh;
   destination.zone.active=source.zone.active;
  }

void QueuePendingCandidate(const TradeCandidate &candidate)
  {
   for(int i=0;i<ArraySize(g_pending_candidates);i++)
     {
      if(!SameCandidate(g_pending_candidates[i],candidate)) continue;
      CopyCandidate(g_pending_candidates[i],candidate);
      return;
     }
   int n=ArraySize(g_pending_candidates);
   ArrayResize(g_pending_candidates,n+1);
   CopyCandidate(g_pending_candidates[n],candidate);
  }

void RemovePendingCandidate(const TradeCandidate &candidate)
  {
   for(int i=ArraySize(g_pending_candidates)-1;i>=0;i--)
     {
      if(!SameCandidate(g_pending_candidates[i],candidate)) continue;
      for(int j=i;j<ArraySize(g_pending_candidates)-1;j++)
         CopyCandidate(g_pending_candidates[j],g_pending_candidates[j+1]);
      ArrayResize(g_pending_candidates,ArraySize(g_pending_candidates)-1);
      return;
     }
  }

bool PendingCandidateExpired(const TradeCandidate &candidate)
  {
   int shift=iBarShift(candidate.symbol,candidate.timeframe,candidate.signal.bar_time,true);
   return shift<1 || shift>MathMax(1,InpPendingSignalExpiryBars);
  }

ENUM_BELLY_DIRECTION OpenPositionDirection(const string symbol)
  {
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || PositionGetString(POSITION_SYMBOL)!=symbol ||
         (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      return (ENUM_POSITION_TYPE)PositionGetInteger(POSITION_TYPE)==POSITION_TYPE_BUY?
             BELLY_BUY:BELLY_SELL;
     }
   return BELLY_NONE;
  }

void RefreshScannerRow(const string symbol,const int row)
  {
   ENUM_BELLY_DIRECTION open_direction=OpenPositionDirection(symbol);
   if(open_direction!=BELLY_NONE)
     {
      g_scanner_rows[row].status=open_direction==BELLY_BUY?"BUY OPEN":"SELL OPEN";
      g_scanner_rows[row].reason="Position open; timer controller manages exits";
      return;
     }
   if(g_scanner_rows[row].status!="BUY READY" && g_scanner_rows[row].status!="SELL READY")
      return;
   MqlTick tick;
   double point=SymbolInfoDouble(symbol,SYMBOL_POINT);
   if(!SymbolInfoTick(symbol,tick) || point<=0.0)
     {
      g_scanner_rows[row].status="SCANNING";
      g_scanner_rows[row].reason="No valid quote for current symbol";
      return;
     }
   if((tick.ask-tick.bid)/point>InpMaximumSpreadPoints)
     {
      g_scanner_rows[row].status="SPREAD TOO HIGH";
      g_scanner_rows[row].reason="Current spread exceeds configured maximum";
      return;
     }
   if(!InpAutoTrading || InpVisualOnly)
     {
      g_scanner_rows[row].status="NO TRADE";
      g_scanner_rows[row].reason=InpVisualOnly?"Visual-only mode: order execution is disabled":
                                                 "Automatic trading is disabled";
      return;
     }
   string reason;
   if(!TradingPermission(symbol,g_scanner_rows[row].direction,reason))
     {
      g_scanner_rows[row].status=StatusFromReason(reason);
      g_scanner_rows[row].reason=reason;
      return;
     }
   g_scanner_rows[row].reason="Confirmed opportunity; waiting for order dispatch";
  }

ENUM_BELLY_DIRECTION CompletedCandleDirection(const MqlRates &rates[],const int count)
  {
   if(count<2) return BELLY_NONE;
   double body=CandleBody(rates[1]);
   double range=CandleRange(rates[1]);
   if(range<=0.0 || body/range<0.25) return BELLY_NONE;
   return Bull(rates[1])?BELLY_BUY:(Bear(rates[1])?BELLY_SELL:BELLY_NONE);
  }

int HigherTimeframeContextBonus(const string symbol,const ENUM_BELLY_DIRECTION direction)
  {
   if(direction==BELLY_NONE) return 0;
   int bonus=0;
   MqlRates context_rates[];
   if(LoadRates(symbol,PERIOD_H4,40,context_rates) &&
      CompletedCandleDirection(context_rates,ArraySize(context_rates))==direction)
      bonus++;
   if(LoadRates(symbol,PERIOD_D1,40,context_rates) &&
      CompletedCandleDirection(context_rates,ArraySize(context_rates))==direction)
      bonus++;
   return bonus;
  }

void AddSignalCandidate(TradeCandidate &candidates[],const string symbol,const int score,
                        const BellySignal &signal,const BellyZone &zone,
                        const ENUM_TIMEFRAMES timeframe)
  {
   if(timeframe!=PERIOD_M1) return;
   if(!DirectionAllowedForSymbol(symbol,signal.direction)) return;
   for(int i=0;i<ArraySize(candidates);i++)
     {
      TradeCandidate existing;
      existing.symbol=symbol;
      existing.timeframe=timeframe;
      existing.signal=signal;
      if(SameCandidate(candidates[i],existing)) return;
     }
   bool predictive_entry=(signal.strategy==SIGNAL_STRATEGY_SPIKE ||
                          signal.strategy==SIGNAL_STRATEGY_ANTI_SPIKE) &&
                         InpEnablePredictiveSpikeEntries &&
                         PredictiveSpikeEntryAllowed(symbol,timeframe);
   if(score<60 && !predictive_entry) return;
   if(!SignalSpacingAllows(symbol,signal.bar_time)) return;
   MqlRates arrow_rates[];
   double arrow_price=0.0;
   if(LoadRates(symbol,timeframe,3,arrow_rates))
      arrow_price=signal.direction==BELLY_BUY?arrow_rates[1].low:arrow_rates[1].high;
   DrawRegularSignalArrow(symbol,timeframe,signal,score,arrow_price);
   if(signal.strategy==SIGNAL_STRATEGY_BELLY && signal.pattern!=PATTERN_NONE)
     {
      long chart=FindOrOpenSymbolChart(symbol);
      if(chart>0) DrawReversalArrow(chart,symbol,signal,arrow_price);
     }
   if(!InpDrawSignals)
      GlobalVariableSet(SignalArrowTimeKey(symbol),(double)signal.bar_time);
   if(!InpAutoTrading || InpVisualOnly ||
      (!SignalScoreAllowsTrading(score) && !predictive_entry) ||
      (signal.strategy==SIGNAL_STRATEGY_BELLY && signal.pattern!=PATTERN_NONE &&
       !InpEnableReversalEntries)) return;
   TradeCandidate candidate;
   candidate.symbol=symbol;
   candidate.score=score;
   candidate.timeframe=timeframe;
   candidate.signal=signal;
   candidate.zone=zone;
   if(signal.strategy==SIGNAL_STRATEGY_SPIKE ||
      signal.strategy==SIGNAL_STRATEGY_ANTI_SPIKE)
      SetSpikeState(symbol,timeframe,SPIKE_STATE_ENTRY_READY,signal.direction,score,
                    iTime(symbol,timeframe,0));
   QueuePendingCandidate(candidate);
   for(int i=0;i<ArraySize(candidates);i++)
     {
      if(!SameCandidate(candidates[i],candidate)) continue;
      CopyCandidate(candidates[i],candidate);
      return;
     }
   int n=ArraySize(candidates);
   ArrayResize(candidates,n+1);
   CopyCandidate(candidates[n],candidate);
  }

int OpportunityScore(const BellySignal &signal,const string symbol,
                     const MqlRates &rates[],const ENUM_BELLY_DIRECTION h1_confirmation)
  {
   MqlTick tick;
   double spread=DBL_MAX;
   double point=SymbolInfoDouble(symbol,SYMBOL_POINT);
   if(point>0.0 && SymbolInfoTick(symbol,tick) && tick.ask>0.0 && tick.bid>0.0)
      spread=(tick.ask-tick.bid)/point;
   double spread_score=spread<=InpMaximumSpreadPoints?10.0:
      (spread<=InpMaximumSpreadPoints*1.5?4.0:0.0);
   double strength_score=MathMin(25.0,MathMax(0.0,signal.strength*3.0));
   double h1_score=!InpEnableH1Confirmation || InpMode==BELLY_M15_INDEPENDENT?5.0:
      (h1_confirmation==signal.direction?15.0:0.0);
   ENUM_BELLY_DIRECTION structure=MarketStructureBias(rates,ArraySize(rates));
   double structure_score=structure==signal.direction?15.0:
      (structure==BELLY_NONE?7.0:0.0);
   ENUM_BELLY_DIRECTION imbalance=ImbalanceDirection(rates,ArraySize(rates));
   double imbalance_score=imbalance==signal.direction?10.0:5.0;
   return (int)MathRound(MathMax(0.0,MathMin(100.0,
      30.0+strength_score+h1_score+structure_score+imbalance_score+spread_score)));
  }

bool SignalScoreAllowsTrading(const int score)
  {
   if(InpTradeStrongSignalsOnly) return score>=80 && score<=100;
   if(score>=80 && score<=100) return true;
   return InpTradeNormalSignals && score>=60 && score<80;
  }

bool DirectionAllowedForSymbol(const string symbol,const ENUM_BELLY_DIRECTION direction)
  {
   if(direction==BELLY_NONE) return false;
   if(HasToken(symbol,"BOOM")) return direction==BELLY_BUY;
   if(HasToken(symbol,"CRASH")) return direction==BELLY_SELL;
   return true;
  }

string SignalArrowTimeKey(const string symbol)
  {
   string owner=IntegerToString((long)AccountInfoInteger(ACCOUNT_LOGIN))+"|"+
                 IntegerToString((long)InpMagicNumber);
   return "SGXA_"+IntegerToString(SymbolHash(owner))+"_"+
          IntegerToString(SymbolHash(symbol))+"_TIME";
  }

bool SignalSpacingAllows(const string symbol,const datetime signal_time)
  {
   string key=SignalArrowTimeKey(symbol);
   if(!GlobalVariableCheck(key)) return true;
   datetime last_time=(datetime)GlobalVariableGet(key);
   if(last_time<=0 || signal_time==last_time) return false;
   int last_shift=iBarShift(symbol,PERIOD_M1,last_time,false);
   int current_shift=iBarShift(symbol,PERIOD_M1,signal_time,false);
   if(last_shift<0 || current_shift<0) return false;
   return last_shift-current_shift-1>=InpMinimumCandlesBetweenSignals;
  }

bool PredictiveSpikeEntryAllowed(const string symbol,const ENUM_TIMEFRAMES timeframe)
  {
   if(timeframe!=PERIOD_M1) return false;
   int index=FindSpikeMonitor(symbol,timeframe);
   if(index<0 || g_spike_monitors[index].score<InpPredictiveSpikeArrowScore)
      return false;
   string key="SGXP_LIVE_"+IntegerToString(SymbolHash(symbol))+"_"+
              IntegerToString((long)g_spike_monitors[index].bar_time);
   if(!GlobalVariableCheck(key)) return false;
   ENUM_BELLY_DIRECTION direction=HasToken(symbol,"BOOM")?BELLY_BUY:
      (HasToken(symbol,"CRASH")?BELLY_SELL:BELLY_NONE);
   return direction!=BELLY_NONE &&
      PredictiveConfluence(symbol,g_spike_monitors[index].current_price,
         g_spike_monitors[index].current_range,g_spike_monitors[index].current_atr,
         direction);
  }

bool DrawRegularSignalArrow(const string symbol,const ENUM_TIMEFRAMES timeframe,
                            const BellySignal &signal,const int score,
                            const double price)
  {
   if(!InpDrawSignals || score<60 || signal.bar_time<=0 || price<=0.0 ||
      !DirectionAllowedForSymbol(symbol,signal.direction) ||
      !SignalSpacingAllows(symbol,signal.bar_time)) return false;
   long chart=FindOrOpenSymbolChart(symbol);
   if(chart<=0) return false;
   string name=g_prefix+"REG_"+IntegerToString((int)timeframe)+"_"+
      IntegerToString((int)signal.strategy)+"_"+IntegerToString((long)signal.bar_time);
   if(ObjectFind(chart,name)>=0) return false;
   if(!ObjectCreate(chart,name,OBJ_ARROW,0,signal.bar_time,price))
     {
      Print("Unable to draw strategy signal for ",symbol," error ",GetLastError());
      return false;
     }
   ObjectSetInteger(chart,name,OBJPROP_ARROWCODE,
                    signal.direction==BELLY_BUY?233:234);
   ObjectSetInteger(chart,name,OBJPROP_COLOR,
                    signal.direction==BELLY_BUY?clrLimeGreen:clrOrangeRed);
   ObjectSetInteger(chart,name,OBJPROP_WIDTH,score>=80?3:1);
   ObjectSetString(chart,name,OBJPROP_TOOLTIP,"");
   GlobalVariableSet(SignalArrowTimeKey(symbol),(double)signal.bar_time);
   ChartRedraw(chart);
   return true;
  }

bool DrawHistoricalRegularArrow(const long chart,const string symbol,
                                const BellySignal &signal,const int score,
                                const double price)
  {
   if(chart<=0 || score<60 || signal.bar_time<=0 || price<=0.0 ||
      !DirectionAllowedForSymbol(symbol,signal.direction)) return false;
   string name=g_prefix+"REG_"+IntegerToString((int)PERIOD_M1)+"_"+
      IntegerToString((int)signal.strategy)+"_"+IntegerToString((long)signal.bar_time);
   if(ObjectFind(chart,name)>=0) return true;
   if(!ObjectCreate(chart,name,OBJ_ARROW,0,signal.bar_time,price))
     {
      Print("Unable to draw historical strategy signal for ",symbol,
            "; error ",GetLastError());
      return false;
     }
   ObjectSetInteger(chart,name,OBJPROP_ARROWCODE,signal.direction==BELLY_BUY?233:234);
   ObjectSetInteger(chart,name,OBJPROP_COLOR,
                    signal.direction==BELLY_BUY?clrLimeGreen:clrOrangeRed);
   ObjectSetInteger(chart,name,OBJPROP_WIDTH,score>=80?3:1);
   ObjectSetString(chart,name,OBJPROP_TOOLTIP,"");
   return true;
  }

bool DrawTrendArrow(const long chart,const string symbol,const datetime when,
                    const ENUM_BELLY_DIRECTION direction)
  {
   if(chart<=0 || when<=0 || direction==BELLY_NONE) return false;
   int shift=iBarShift(symbol,PERIOD_M1,when,true);
   if(shift<0) return false;
   double price=direction==BELLY_BUY?iLow(symbol,PERIOD_M1,shift):
                                      iHigh(symbol,PERIOD_M1,shift);
   if(price<=0.0) return false;
   string name=g_prefix+"CONT_TREND_"+IntegerToString((long)when);
   if(ObjectFind(chart,name)>=0) return true;
   if(!ObjectCreate(chart,name,OBJ_ARROW,0,when,price))
     {
      Print("Unable to draw strong-trend arrow for ",symbol,
            "; error ",GetLastError());
      return false;
     }
   ObjectSetInteger(chart,name,OBJPROP_ARROWCODE,direction==BELLY_BUY?241:242);
   ObjectSetInteger(chart,name,OBJPROP_COLOR,direction==BELLY_BUY?clrLimeGreen:clrRed);
   ObjectSetInteger(chart,name,OBJPROP_WIDTH,2);
   ObjectSetString(chart,name,OBJPROP_TOOLTIP,"");
   return true;
  }

bool DrawReversalArrow(const long chart,const string symbol,const BellySignal &signal,
                       const double price)
  {
   if(!InpEnableReversalSignals || chart<=0 || signal.pattern==PATTERN_NONE ||
      signal.bar_time<=0 || price<=0.0 ||
      !DirectionAllowedForSymbol(symbol,signal.direction)) return false;
   string name=g_prefix+"REV_"+IntegerToString((long)signal.bar_time)+"_"+
               IntegerToString((int)signal.direction);
   if(ObjectFind(chart,name)>=0) return true;
   if(!ObjectCreate(chart,name,OBJ_ARROW,0,signal.bar_time,price)) return false;
   ObjectSetInteger(chart,name,OBJPROP_ARROWCODE,signal.direction==BELLY_BUY?225:226);
   ObjectSetInteger(chart,name,OBJPROP_COLOR,
                    signal.direction==BELLY_BUY?clrAqua:clrMagenta);
   ObjectSetInteger(chart,name,OBJPROP_WIDTH,2);
   ObjectSetInteger(chart,name,OBJPROP_SELECTABLE,false);
   ObjectSetInteger(chart,name,OBJPROP_HIDDEN,true);
   ObjectSetString(chart,name,OBJPROP_TOOLTIP,"");
   return true;
  }

ENUM_BELLY_DIRECTION MarketStructureBiasAt(const MqlRates &rates[],const int count,
                                           const int signal_shift)
  {
   int radius=MathMax(1,InpPivotLeftRight);
   int limit=MathMin(count-radius-1,signal_shift+MathMax(40,InpZoneLookbackBars));
   int recent_high=-1,previous_high=-1,recent_low=-1,previous_low=-1;
   for(int shift=signal_shift+radius+1;shift<limit;shift++)
     {
      if(recent_high<0 && IsPivot(rates,count,shift,radius,true))
         recent_high=shift;
      else if(recent_high>=0 && previous_high<0 &&
              IsPivot(rates,count,shift,radius,true))
         previous_high=shift;
      if(recent_low<0 && IsPivot(rates,count,shift,radius,false))
         recent_low=shift;
      else if(recent_low>=0 && previous_low<0 &&
              IsPivot(rates,count,shift,radius,false))
         previous_low=shift;
      if(previous_high>=0 && previous_low>=0) break;
     }
   if(recent_high<0 || previous_high<0 || recent_low<0 || previous_low<0)
      return BELLY_NONE;
   if(rates[recent_high].high>rates[previous_high].high &&
      rates[recent_low].low>rates[previous_low].low) return BELLY_BUY;
   if(rates[recent_high].high<rates[previous_high].high &&
      rates[recent_low].low<rates[previous_low].low) return BELLY_SELL;
   if(rates[signal_shift].close>rates[previous_high].high) return BELLY_BUY;
   if(rates[signal_shift].close<rates[previous_low].low) return BELLY_SELL;
   return BELLY_NONE;
  }

ENUM_BELLY_DIRECTION StrongTrendAt(const string symbol,const int shift,
                                   const MqlRates &rates[],const double &ema9[],
                                   const double &ema21[],const double &ema50[],
                                   const double &ema200[],const double &adx[])
  {
   if(shift<1 || shift+15>=ArraySize(rates) ||
      shift>=ArraySize(ema9) || shift>=ArraySize(ema21) ||
      shift>=ArraySize(ema50) || shift>=ArraySize(ema200) ||
      shift>=ArraySize(adx)) return BELLY_NONE;
   double atr=MeanTrueRange(rates,shift,14);
   if(atr<=0.0 || adx[shift]<InpMinimumTrendADX) return BELLY_NONE;
   double fast_separation=MathAbs(ema9[shift]-ema21[shift]);
   double middle_separation=MathAbs(ema21[shift]-ema50[shift]);
   double slow_separation=MathAbs(ema50[shift]-ema200[shift]);
   if(fast_separation<atr*InpTrendMinimumSeparationATR ||
      middle_separation<atr*InpTrendMinimumSeparationATR ||
      slow_separation<atr*InpTrendMinimumSeparationATR) return BELLY_NONE;
   ENUM_BELLY_DIRECTION structure=MarketStructureBiasAt(rates,ArraySize(rates),shift);
   bool rising=ema9[shift]>ema9[shift+3] && ema21[shift]>ema21[shift+3] &&
               ema50[shift]>ema50[shift+3];
   bool falling=ema9[shift]<ema9[shift+3] && ema21[shift]<ema21[shift+3] &&
                ema50[shift]<ema50[shift+3];
   bool bullish_momentum=rates[shift].close>rates[shift].open &&
                         rates[shift].close>rates[shift+1].close;
   bool bearish_momentum=rates[shift].close<rates[shift].open &&
                         rates[shift].close<rates[shift+1].close;
   bool up=ema9[shift]>ema21[shift] && ema21[shift]>ema50[shift] &&
           ema50[shift]>ema200[shift] && rates[shift].close>ema50[shift] &&
           rates[shift].close>ema200[shift] && rising && bullish_momentum &&
           structure==BELLY_BUY;
   bool down=ema9[shift]<ema21[shift] && ema21[shift]<ema50[shift] &&
             ema50[shift]<ema200[shift] && rates[shift].close<ema50[shift] &&
             rates[shift].close<ema200[shift] && falling && bearish_momentum &&
             structure==BELLY_SELL;
   if(up && HasToken(symbol,"BOOM")) return BELLY_BUY;
   if(down && HasToken(symbol,"CRASH")) return BELLY_SELL;
   return BELLY_NONE;
  }

bool TrendSignalStillValid(const string symbol,const ENUM_TIMEFRAMES timeframe,
                           const BellySignal &signal)
  {
   if(!InpEnableTrendContinuationEntries || timeframe!=PERIOD_M1 ||
      signal.direction==BELLY_NONE) return false;
   int signal_shift=iBarShift(symbol,timeframe,signal.bar_time,true);
   if(signal_shift<1 || signal_shift>MathMax(1,InpPendingSignalExpiryBars)) return false;
   MqlRates rates[];
   int requested=220;
   if(!LoadRates(symbol,timeframe,requested,rates,signal_shift-1) ||
      ArraySize(rates)<requested) return false;
   int handles[5];
   int periods[4]={9,21,50,200};
   for(int index=0;index<4;index++)
     {
      handles[index]=iMA(symbol,timeframe,periods[index],0,MODE_EMA,PRICE_CLOSE);
      if(handles[index]==INVALID_HANDLE)
        {
         for(int release=0;release<index;release++) IndicatorRelease(handles[release]);
         return false;
        }
     }
   handles[4]=iADX(symbol,timeframe,14);
   if(handles[4]==INVALID_HANDLE)
     {
      for(int release=0;release<4;release++) IndicatorRelease(handles[release]);
      return false;
     }
   double ema9[],ema21[],ema50[],ema200[],adx[];
   ArraySetAsSeries(ema9,true);
   ArraySetAsSeries(ema21,true);
   ArraySetAsSeries(ema50,true);
   ArraySetAsSeries(ema200,true);
   ArraySetAsSeries(adx,true);
   bool copied=CopyBuffer(handles[0],0,signal_shift-1,requested,ema9)>=requested &&
      CopyBuffer(handles[1],0,signal_shift-1,requested,ema21)>=requested &&
      CopyBuffer(handles[2],0,signal_shift-1,requested,ema50)>=requested &&
      CopyBuffer(handles[3],0,signal_shift-1,requested,ema200)>=requested &&
      CopyBuffer(handles[4],0,signal_shift-1,requested,adx)>=requested;
   for(int index=0;index<5;index++) IndicatorRelease(handles[index]);
   if(!copied) return false;
   return StrongTrendAt(symbol,1,rates,ema9,ema21,ema50,ema200,adx)==signal.direction;
  }

string HistoricalScanKey(const string symbol,const long chart=0)
  {
   string identity=symbol+"|"+IntegerToString(chart);
   return "SGXH2_"+IntegerToString(SymbolHash(identity))+"_OLDEST";
  }

string TrendArrowTimeKey(const string symbol)
  {
   return "SGXT_"+IntegerToString(SymbolHash(symbol))+"_TIME";
  }

int HistoricalSignalScore(const BellySignal &signal,const string symbol,
                          const MqlRates &rates[])
  {
   double point=SymbolInfoDouble(symbol,SYMBOL_POINT);
   double spread_score=0.0;
   if(point>0.0 && rates[1].spread>0)
     {
      double spread=(double)rates[1].spread;
      spread_score=spread<=InpMaximumSpreadPoints?10.0:
         (spread<=InpMaximumSpreadPoints*1.5?4.0:0.0);
     }
   double strength_score=MathMin(25.0,MathMax(0.0,signal.strength*3.0));
   ENUM_BELLY_DIRECTION h1_direction=BELLY_NONE;
   if(!InpEnableH1Confirmation || InpMode==BELLY_M15_INDEPENDENT)
      h1_direction=signal.direction;
   else
     {
      int h1_shift=iBarShift(symbol,InpConfirmationTimeframe,signal.bar_time,false);
      MqlRates h1_rates[];
      if(h1_shift>=0 &&
         LoadRates(symbol,InpConfirmationTimeframe,40,h1_rates,h1_shift))
         h1_direction=CompletedCandleDirection(h1_rates,ArraySize(h1_rates));
     }
   double h1_score=!InpEnableH1Confirmation || InpMode==BELLY_M15_INDEPENDENT?5.0:
      (h1_direction==signal.direction?15.0:0.0);
   ENUM_BELLY_DIRECTION structure=MarketStructureBias(rates,ArraySize(rates));
   double structure_score=structure==signal.direction?15.0:
      (structure==BELLY_NONE?7.0:0.0);
   ENUM_BELLY_DIRECTION imbalance=ImbalanceDirection(rates,ArraySize(rates));
   double imbalance_score=imbalance==signal.direction?10.0:5.0;
   return (int)MathRound(MathMax(0.0,MathMin(100.0,
      30.0+strength_score+h1_score+structure_score+imbalance_score+spread_score)));
  }

void ScanHistoricalStrategySignals(const long chart,const string symbol,const int bars)
  {
   if(chart<=0 || bars<40) return;
   int last_arrow_shift=-1;
   int last_reversal_shift=-1;
   datetime last_arrow_time=0;
   for(int shift=bars-40;shift>=1;shift--)
     {
      BellySignal selected;
      selected.direction=BELLY_NONE;
      selected.strategy=SIGNAL_STRATEGY_NONE;
      int selected_score=0;
      BellyZone zones[];
      MqlRates rates[];
      if(!GetSignal(symbol,PERIOD_M1,selected,zones,rates,shift))
         continue;
      if(InpEnableReversalSignals && StrategyModeAllows(SIGNAL_STRATEGY_BELLY) &&
         selected.pattern!=PATTERN_NONE &&
         DirectionAllowedForSymbol(symbol,selected.direction) &&
         (last_reversal_shift<0 ||
          last_reversal_shift-shift-1>=InpMinimumCandlesBetweenSignals))
        {
         double reversal_price=selected.direction==BELLY_BUY?rates[1].low:rates[1].high;
         if(DrawReversalArrow(chart,symbol,selected,reversal_price))
            last_reversal_shift=shift;
        }
      if(StrategyModeAllows(SIGNAL_STRATEGY_BELLY) &&
         selected.direction!=BELLY_NONE &&
         ((selected.direction==BELLY_BUY && InpEnableBuy) ||
          (selected.direction==BELLY_SELL && InpEnableSell)))
         selected_score=HistoricalSignalScore(selected,symbol,rates);
      else
         selected.direction=BELLY_NONE;

      for(int strategy_index=0;strategy_index<2;strategy_index++)
        {
         ENUM_SIGNAL_STRATEGY strategy=strategy_index==0?
            SIGNAL_STRATEGY_SPIKE:SIGNAL_STRATEGY_ANTI_SPIKE;
         if(!StrategyModeAllows(strategy)) continue;
         BellySignal candidate;
         bool detected=strategy==SIGNAL_STRATEGY_SPIKE?
            DetectSpikeSignal(rates,ArraySize(rates),candidate):
            DetectAntiSpikeSignal(rates,ArraySize(rates),candidate);
         if(!detected || candidate.direction==BELLY_NONE ||
            (candidate.direction==BELLY_BUY && !InpEnableBuy) ||
            (candidate.direction==BELLY_SELL && !InpEnableSell)) continue;
         int score=HistoricalSignalScore(candidate,symbol,rates);
         if(score>selected_score)
           {
            selected=candidate;
            selected_score=score;
           }
        }
      if(selected.direction==BELLY_NONE || selected_score<60 ||
         !DirectionAllowedForSymbol(symbol,selected.direction)) continue;
      if(last_arrow_shift>=0 &&
         last_arrow_shift-shift-1<InpMinimumCandlesBetweenSignals) continue;
      double price=selected.direction==BELLY_BUY?rates[1].low:rates[1].high;
      if(DrawHistoricalRegularArrow(chart,symbol,selected,selected_score,price))
        {
         last_arrow_shift=shift;
         last_arrow_time=selected.bar_time;
        }
     }
   if(last_arrow_time>0)
      GlobalVariableSet(SignalArrowTimeKey(symbol),(double)last_arrow_time);
  }

bool ScanHistoricalTrendSignals(const long chart,const string symbol,const int bars)
  {
   if(chart<=0 || (!HasToken(symbol,"BOOM") && !HasToken(symbol,"CRASH"))) return true;
   if(bars<220) return false;
   int handles[5];
   int periods[4]={9,21,50,200};
   for(int i=0;i<4;i++)
     {
      handles[i]=iMA(symbol,PERIOD_M1,periods[i],0,MODE_EMA,PRICE_CLOSE);
      if(handles[i]==INVALID_HANDLE)
        {
         Print("Unable to create historical trend EMA ",periods[i]," for ",symbol,
               "; error ",GetLastError());
         for(int j=0;j<i;j++) IndicatorRelease(handles[j]);
         return false;
        }
     }
   handles[4]=iADX(symbol,PERIOD_M1,14);
   if(handles[4]==INVALID_HANDLE)
     {
      Print("Unable to create ADX(14) for ",symbol,"; error ",GetLastError());
      for(int j=0;j<4;j++) IndicatorRelease(handles[j]);
      return false;
     }
   double ema9[],ema21[],ema50[],ema200[],adx[];
   ArraySetAsSeries(ema9,true);
   ArraySetAsSeries(ema21,true);
   ArraySetAsSeries(ema50,true);
   ArraySetAsSeries(ema200,true);
   ArraySetAsSeries(adx,true);
   int copied9=CopyBuffer(handles[0],0,0,bars,ema9);
   int copied21=CopyBuffer(handles[1],0,0,bars,ema21);
   int copied50=CopyBuffer(handles[2],0,0,bars,ema50);
   int copied200=CopyBuffer(handles[3],0,0,bars,ema200);
   int copied_adx=CopyBuffer(handles[4],0,0,bars,adx);
   if(copied9<bars || copied21<bars || copied50<bars ||
      copied200<bars || copied_adx<bars)
     {
      Print("Unable to load full EMA/ADX history for ",symbol,
            "; error ",GetLastError());
      for(int j=0;j<5;j++) IndicatorRelease(handles[j]);
      return false;
     }
   MqlRates rates[];
   ArraySetAsSeries(rates,true);
   int copied=CopyRates(symbol,PERIOD_M1,0,bars,rates);
   if(copied<220)
     {
      for(int j=0;j<5;j++) IndicatorRelease(handles[j]);
      return false;
     }
   int last_arrow_shift=-1;
   datetime last_arrow_time=0;
   for(int shift=copied-16;shift>=1;shift--)
     {
      ENUM_BELLY_DIRECTION direction=StrongTrendAt(symbol,shift,rates,ema9,ema21,
                                                   ema50,ema200,adx);
      if(direction==BELLY_NONE) continue;
      ENUM_BELLY_DIRECTION older=StrongTrendAt(symbol,shift+1,rates,ema9,ema21,
                                               ema50,ema200,adx);
      if(older==direction) continue;
      if(last_arrow_shift>=0 &&
         last_arrow_shift-shift-1<InpTrendArrowCooldownCandles) continue;
      if(DrawTrendArrow(chart,symbol,rates[shift].time,direction))
        {
         last_arrow_shift=shift;
         last_arrow_time=rates[shift].time;
        }
     }
   if(last_arrow_time>0)
      GlobalVariableSet(TrendArrowTimeKey(symbol),(double)last_arrow_time);
   for(int i=0;i<5;i++) IndicatorRelease(handles[i]);
   return true;
  }

void ScanHistoricalChart(const long chart,const string symbol)
  {
   if(chart<=0) return;
   int bars=Bars(symbol,PERIOD_M1);
   if(bars<40) return;
   datetime oldest=iTime(symbol,PERIOD_M1,bars-1);
   if(oldest<=0) return;
   string key=HistoricalScanKey(symbol,chart);
   if(GlobalVariableCheck(key) && (datetime)GlobalVariableGet(key)==oldest)
      return;
   ScanHistoricalStrategySignals(chart,symbol,bars);
   if(!ScanHistoricalTrendSignals(chart,symbol,bars)) return;
   GlobalVariableSet(key,(double)oldest);
   ChartRedraw(chart);
  }

bool ScanLiveTrendSignal(const long chart,const string symbol,BellySignal &signal,
                         int &score)
  {
   signal.direction=BELLY_NONE;
   signal.pattern=PATTERN_NONE;
   signal.bar_time=0;
   signal.strength=0;
   signal.zone_index=-1;
   signal.strategy=SIGNAL_STRATEGY_BELLY;
   score=0;
   if(!HasToken(symbol,"BOOM") && !HasToken(symbol,"CRASH")) return false;
   datetime current_bar=iTime(symbol,PERIOD_M1,0);
   if(current_bar<=0) return false;
   string checked_key=HistoricalScanKey(symbol)+"_LIVE";
   if(GlobalVariableCheck(checked_key) &&
      (datetime)GlobalVariableGet(checked_key)==current_bar) return false;
   int bars=Bars(symbol,PERIOD_M1);
   if(bars<220) return false;
   int handles[5];
   int periods[4]={9,21,50,200};
   for(int i=0;i<4;i++)
     {
      handles[i]=iMA(symbol,PERIOD_M1,periods[i],0,MODE_EMA,PRICE_CLOSE);
      if(handles[i]==INVALID_HANDLE)
        {
         for(int j=0;j<i;j++) IndicatorRelease(handles[j]);
         return false;
        }
     }
   handles[4]=iADX(symbol,PERIOD_M1,14);
   if(handles[4]==INVALID_HANDLE)
     {
      for(int i=0;i<4;i++) IndicatorRelease(handles[i]);
      return false;
     }
   bool fresh=false;
   double ema9[],ema21[],ema50[],ema200[],adx[];
   ArraySetAsSeries(ema9,true);
   ArraySetAsSeries(ema21,true);
   ArraySetAsSeries(ema50,true);
   ArraySetAsSeries(ema200,true);
   ArraySetAsSeries(adx,true);
   bool copied=CopyBuffer(handles[0],0,0,220,ema9)>=220 &&
      CopyBuffer(handles[1],0,0,220,ema21)>=220 &&
      CopyBuffer(handles[2],0,0,220,ema50)>=220 &&
      CopyBuffer(handles[3],0,0,220,ema200)>=220 &&
      CopyBuffer(handles[4],0,0,220,adx)>=220;
   MqlRates rates[];
   ArraySetAsSeries(rates,true);
   if(copied && CopyRates(symbol,PERIOD_M1,0,220,rates)>=220)
     {
      ENUM_BELLY_DIRECTION direction=StrongTrendAt(symbol,1,rates,ema9,ema21,
                                                   ema50,ema200,adx);
      ENUM_BELLY_DIRECTION older=StrongTrendAt(symbol,2,rates,ema9,ema21,
                                               ema50,ema200,adx);
      if(direction!=BELLY_NONE && older!=direction)
        {
         bool allow=true;
         string last_key=TrendArrowTimeKey(symbol);
         if(GlobalVariableCheck(last_key))
           {
            int last_shift=iBarShift(symbol,PERIOD_M1,
               (datetime)GlobalVariableGet(last_key),true);
            if(last_shift>=0 &&
               last_shift-1-1<InpTrendArrowCooldownCandles) allow=false;
           }
         if(allow)
           {
            long arrow_chart=chart>0?chart:FindOrOpenSymbolChart(symbol);
            if(arrow_chart>0 && DrawTrendArrow(arrow_chart,symbol,rates[1].time,direction))
              {
               GlobalVariableSet(TrendArrowTimeKey(symbol),(double)rates[1].time);
               signal.direction=direction;
               signal.bar_time=rates[1].time;
               signal.strength=6;
               score=OpportunityScore(signal,symbol,rates,direction);
               fresh=true;
              }
           }
        }
      GlobalVariableSet(checked_key,(double)current_bar);
     }
   for(int i=0;i<5;i++) IndicatorRelease(handles[i]);
   return fresh;
  }

string SpikeStateName(const ENUM_SPIKE_STATE state)
  {
   switch(state)
     {
      case SPIKE_STATE_WATCH: return "SPIKE WATCH";
      case SPIKE_STATE_DEVELOPING: return "SPIKE DEVELOPING";
      case SPIKE_STATE_CONFIRMED: return "SPIKE CONFIRMED";
      case SPIKE_STATE_ENTRY_READY: return "ENTRY READY";
      case SPIKE_STATE_TRADE_EXECUTED: return "TRADE EXECUTED";
      case SPIKE_STATE_EXHAUSTED: return "SPIKE EXHAUSTED";
      case SPIKE_STATE_COMPLETED: return "SPIKE COMPLETED";
      case SPIKE_STATE_INVALIDATED: return "INVALIDATED";
      case SPIKE_STATE_EXPIRED: return "EXPIRED";
      default: return "NORMAL";
     }
  }

string SpikeMonitorKey(const string symbol,const ENUM_TIMEFRAMES timeframe,
                       const string suffix)
  {
   string identity=symbol+"|"+IntegerToString((int)timeframe);
   string owner=IntegerToString((long)AccountInfoInteger(ACCOUNT_LOGIN))+"|"+
                 IntegerToString((long)InpMagicNumber);
   return "SGXS_"+IntegerToString(SymbolHash(owner))+"_"+
          IntegerToString(SymbolHash(identity))+"_"+suffix;
  }

int FindSpikeMonitor(const string symbol,const ENUM_TIMEFRAMES timeframe)
  {
   for(int i=0;i<ArraySize(g_spike_monitors);i++)
      if(g_spike_monitors[i].symbol==symbol &&
         g_spike_monitors[i].timeframe==timeframe) return i;
   return -1;
  }

int EnsureSpikeMonitor(const string symbol,const ENUM_TIMEFRAMES timeframe,
                       const datetime bar_time)
  {
   int index=FindSpikeMonitor(symbol,timeframe);
   if(index>=0) return index;
   index=ArraySize(g_spike_monitors);
   if(ArrayResize(g_spike_monitors,index+1)!=index+1) return -1;
   g_spike_monitors[index].symbol=symbol;
   g_spike_monitors[index].timeframe=timeframe;
   g_spike_monitors[index].state=SPIKE_STATE_NORMAL;
   g_spike_monitors[index].direction=BELLY_NONE;
   g_spike_monitors[index].score=0;
   g_spike_monitors[index].bar_time=bar_time;
   g_spike_monitors[index].state_time=0;
   g_spike_monitors[index].last_tick_price=0.0;
   g_spike_monitors[index].last_tick_delta=0.0;
   g_spike_monitors[index].current_price=0.0;
   g_spike_monitors[index].current_atr=0.0;
   g_spike_monitors[index].current_range=0.0;
   g_spike_monitors[index].last_tick_time_msc=0;
   g_spike_monitors[index].consecutive_ticks=0;
   string saved_bar_key=SpikeMonitorKey(symbol,timeframe,"BAR");
   if(GlobalVariableCheck(saved_bar_key) &&
      (datetime)GlobalVariableGet(saved_bar_key)==bar_time)
     {
      string state_key=SpikeMonitorKey(symbol,timeframe,"STATE");
      string score_key=SpikeMonitorKey(symbol,timeframe,"SCORE");
      string time_key=SpikeMonitorKey(symbol,timeframe,"TIME");
      string direction_key=SpikeMonitorKey(symbol,timeframe,"DIR");
      if(GlobalVariableCheck(state_key))
         g_spike_monitors[index].state=(ENUM_SPIKE_STATE)(int)GlobalVariableGet(state_key);
      if(GlobalVariableCheck(score_key))
         g_spike_monitors[index].score=(int)GlobalVariableGet(score_key);
      if(GlobalVariableCheck(time_key))
         g_spike_monitors[index].state_time=(datetime)GlobalVariableGet(time_key);
      if(GlobalVariableCheck(direction_key))
         g_spike_monitors[index].direction=(ENUM_BELLY_DIRECTION)(int)
                                             GlobalVariableGet(direction_key);
      string price_key=SpikeMonitorKey(symbol,timeframe,"PRICE");
      string atr_key=SpikeMonitorKey(symbol,timeframe,"ATR");
      string range_key=SpikeMonitorKey(symbol,timeframe,"RANGE");
      if(GlobalVariableCheck(price_key))
         g_spike_monitors[index].current_price=GlobalVariableGet(price_key);
      if(GlobalVariableCheck(atr_key))
         g_spike_monitors[index].current_atr=GlobalVariableGet(atr_key);
      if(GlobalVariableCheck(range_key))
         g_spike_monitors[index].current_range=GlobalVariableGet(range_key);
     }
   return index;
  }

void PersistSpikeMonitor(const int index)
  {
   if(index<0 || index>=ArraySize(g_spike_monitors)) return;
   GlobalVariableSet(SpikeMonitorKey(g_spike_monitors[index].symbol,
      g_spike_monitors[index].timeframe,"BAR"),(double)g_spike_monitors[index].bar_time);
   GlobalVariableSet(SpikeMonitorKey(g_spike_monitors[index].symbol,
      g_spike_monitors[index].timeframe,"STATE"),(double)g_spike_monitors[index].state);
   GlobalVariableSet(SpikeMonitorKey(g_spike_monitors[index].symbol,
      g_spike_monitors[index].timeframe,"SCORE"),(double)g_spike_monitors[index].score);
   GlobalVariableSet(SpikeMonitorKey(g_spike_monitors[index].symbol,
      g_spike_monitors[index].timeframe,"TIME"),(double)g_spike_monitors[index].state_time);
   GlobalVariableSet(SpikeMonitorKey(g_spike_monitors[index].symbol,
      g_spike_monitors[index].timeframe,"DIR"),(double)g_spike_monitors[index].direction);
   GlobalVariableSet(SpikeMonitorKey(g_spike_monitors[index].symbol,
      g_spike_monitors[index].timeframe,"PRICE"),g_spike_monitors[index].current_price);
   GlobalVariableSet(SpikeMonitorKey(g_spike_monitors[index].symbol,
      g_spike_monitors[index].timeframe,"ATR"),g_spike_monitors[index].current_atr);
   GlobalVariableSet(SpikeMonitorKey(g_spike_monitors[index].symbol,
      g_spike_monitors[index].timeframe,"RANGE"),g_spike_monitors[index].current_range);
  }

void SetSpikeState(const string symbol,const ENUM_TIMEFRAMES timeframe,
                   const ENUM_SPIKE_STATE state,const ENUM_BELLY_DIRECTION direction,
                   const int score,const datetime bar_time)
  {
   int index=EnsureSpikeMonitor(symbol,timeframe,bar_time);
   if(index<0) return;
   bool new_bar=g_spike_monitors[index].bar_time!=bar_time;
   bool state_changed=new_bar || g_spike_monitors[index].state!=state ||
                      g_spike_monitors[index].direction!=direction;
   int bounded_score=MathMax(0,MathMin(100,score));
   bool score_changed=g_spike_monitors[index].score!=bounded_score;
   if(new_bar)
     {
      g_spike_monitors[index].bar_time=bar_time;
      g_spike_monitors[index].state=SPIKE_STATE_NORMAL;
      g_spike_monitors[index].last_tick_price=0.0;
      g_spike_monitors[index].last_tick_delta=0.0;
      g_spike_monitors[index].current_price=0.0;
      g_spike_monitors[index].current_atr=0.0;
      g_spike_monitors[index].current_range=0.0;
      g_spike_monitors[index].last_tick_time_msc=0;
      g_spike_monitors[index].consecutive_ticks=0;
     }
   g_spike_monitors[index].state=state;
   g_spike_monitors[index].direction=direction;
   g_spike_monitors[index].score=bounded_score;
   if(state_changed) g_spike_monitors[index].state_time=TimeCurrent();
   if(state_changed || score_changed)
      PersistSpikeMonitor(index);
   int row=FindScannerRow(symbol);
   if(row>=0)
      g_scanner_rows[row].spike_text=StringFormat("%s %d/100",
         SpikeStateName(state),g_spike_monitors[index].score);
  }

void CheckDevelopingSpike(const string symbol,const ENUM_TIMEFRAMES timeframe)
  {
   if((!StrategyModeAllows(SIGNAL_STRATEGY_SPIKE) &&
       !StrategyModeAllows(SIGNAL_STRATEGY_ANTI_SPIKE))) return;
   MqlTick tick;
   if(!SymbolInfoTick(symbol,tick) || tick.time<=0 ||
      TimeCurrent()-tick.time>MathMax(60,PeriodSeconds(timeframe))) return;
   MqlRates rates[];
   if(!LoadRates(symbol,timeframe,40,rates)) return;
   double atr=MeanTrueRange(rates,3,14);
   if(atr<=0.0) return;
   double range=CandleRange(rates[0]);
   double historical=0.0;
   int used=0;
   for(int i=3;i<13 && i<ArraySize(rates);i++)
     {
      double prior_range=CandleRange(rates[i]);
      if(prior_range>0.0) { historical+=prior_range; used++; }
     }
   if(used==0) return;
   historical/=used;
   int index=EnsureSpikeMonitor(symbol,timeframe,rates[0].time);
   if(index<0) return;
   bool new_bar=g_spike_monitors[index].bar_time!=rates[0].time;
   if(new_bar)
     {
      if(g_spike_monitors[index].state==SPIKE_STATE_TRADE_EXECUTED)
        {
         g_spike_monitors[index].state=SPIKE_STATE_COMPLETED;
         g_spike_monitors[index].state_time=TimeCurrent();
        }
      else g_spike_monitors[index].state=SPIKE_STATE_NORMAL;
      g_spike_monitors[index].bar_time=rates[0].time;
      g_spike_monitors[index].state_time=TimeCurrent();
      g_spike_monitors[index].direction=BELLY_NONE;
      g_spike_monitors[index].score=0;
      g_spike_monitors[index].last_tick_price=0.0;
      g_spike_monitors[index].last_tick_delta=0.0;
      g_spike_monitors[index].last_tick_time_msc=0;
      g_spike_monitors[index].consecutive_ticks=0;
     }
   double mid=(tick.bid+tick.ask)*0.5;
   bool new_tick=(ulong)tick.time_msc!=g_spike_monitors[index].last_tick_time_msc;
   double tick_delta=new_tick && g_spike_monitors[index].last_tick_price>0.0?
                     mid-g_spike_monitors[index].last_tick_price:0.0;
   int tick_direction=tick_delta>0.0?1:(tick_delta<0.0?-1:0);
   ENUM_BELLY_DIRECTION candle_direction=rates[0].close>rates[0].open?BELLY_BUY:
      (rates[0].close<rates[0].open?BELLY_SELL:
       (mid>=rates[0].open?BELLY_BUY:BELLY_SELL));
   if(new_tick && g_spike_monitors[index].last_tick_price>0.0)
     {
      if(tick_direction==0) g_spike_monitors[index].consecutive_ticks=0;
      else if((tick_direction>0 && candle_direction==BELLY_BUY) ||
              (tick_direction<0 && candle_direction==BELLY_SELL))
         g_spike_monitors[index].consecutive_ticks++;
      else g_spike_monitors[index].consecutive_ticks=0;
     }
   bool accelerating=new_tick && tick_direction!=0 &&
      g_spike_monitors[index].last_tick_delta!=0.0 &&
      MathAbs(tick_delta)>MathAbs(g_spike_monitors[index].last_tick_delta)*1.15;
   if(new_tick)
     {
      g_spike_monitors[index].last_tick_price=mid;
      g_spike_monitors[index].last_tick_delta=tick_delta;
      g_spike_monitors[index].last_tick_time_msc=(ulong)tick.time_msc;
     }
   double range_atr=range/atr;
   double history_ratio=historical>0.0?range/historical:0.0;
   double body_ratio=range>0.0?CandleBody(rates[0])/range:0.0;
   double momentum=MathAbs(mid-rates[0].open)/atr;
   double score=0.0;
   score+=MathMin(25.0,MathMax(0.0,(range_atr/InpEarlySpikeWarningATR-0.65)*10.0));
   score+=MathMin(15.0,MathMax(0.0,(history_ratio/InpSpikeHistoryRangeMultiplier-0.65)*8.0));
   score+=MathMin(20.0,momentum*10.0);
   score+=MathMin(15.0,g_spike_monitors[index].consecutive_ticks*3.0);
   if(accelerating) score+=10.0;
   if(body_ratio>=InpSpikeBodyRangePercent/100.0) score+=5.0;
   if(range>=atr*InpDevelopingSpikeWarningATR) score+=5.0;
   if(range>=atr*InpStrongSpikeWarningATR) score+=5.0;
   double prior_average=0.0;
   int prior_used=0;
   for(int i=3;i<8 && i<ArraySize(rates);i++)
     {
      double prior=CandleRange(rates[i]);
      if(prior>0.0) { prior_average+=prior; prior_used++; }
     }
   if(prior_used>0 && prior_average/prior_used<atr*0.75) score+=5.0;
   score=MathMax(0.0,MathMin(100.0,score));
   double upper_wick=rates[0].high-MathMax(rates[0].open,rates[0].close);
   double lower_wick=MathMin(rates[0].open,rates[0].close)-rates[0].low;
   double opposing_wick=candle_direction==BELLY_BUY?upper_wick:lower_wick;
   ENUM_SPIKE_STATE next_state=SPIKE_STATE_NORMAL;
   if(score>=InpSpikeConfirmedScore) next_state=SPIKE_STATE_CONFIRMED;
   else if(score>=InpSpikeDevelopingScore) next_state=SPIKE_STATE_DEVELOPING;
   else if(score>=InpSpikeWatchScore) next_state=SPIKE_STATE_WATCH;
   if(score>=InpSpikeWatchScore && CandleBody(rates[0])>0.0 &&
      opposing_wick>=CandleBody(rates[0])*1.5)
      next_state=SPIKE_STATE_EXHAUSTED;
   ENUM_SPIKE_STATE previous_state=g_spike_monitors[index].state;
   if(previous_state==SPIKE_STATE_ENTRY_READY ||
      previous_state==SPIKE_STATE_TRADE_EXECUTED)
      next_state=previous_state;
   g_spike_monitors[index].score=(int)MathRound(score);
   g_spike_monitors[index].direction=candle_direction;
   g_spike_monitors[index].current_price=mid;
   g_spike_monitors[index].current_atr=atr;
   g_spike_monitors[index].current_range=range;
   ENUM_BELLY_DIRECTION expected_direction=HasToken(symbol,"BOOM")?BELLY_BUY:
      (HasToken(symbol,"CRASH")?BELLY_SELL:BELLY_NONE);
   string prediction_key="SGXP_LIVE_"+IntegerToString(SymbolHash(symbol))+"_"+
                       IntegerToString((long)rates[0].time);
   if(timeframe==PERIOD_M1 && score>=InpPredictiveSpikeArrowScore &&
      expected_direction!=BELLY_NONE && !GlobalVariableCheck(prediction_key) &&
      PredictiveConfluence(symbol,mid,range,atr,expected_direction))
     {
      GlobalVariableSet(prediction_key,(double)TimeCurrent());
      RecordSpikePrediction(symbol,timeframe,rates[0].time,mid,(int)MathRound(score),
                            SPIKE_STATE_CONFIRMED);
      g_spike_monitors[index].direction=expected_direction;
      long predictive_chart=FindOrOpenSymbolChart(symbol);
      if(predictive_chart>0)
         DrawSpikePredictionMarker(predictive_chart,symbol,timeframe,rates[0].time,
                                   mid,(int)MathRound(score),SPIKE_STATE_CONFIRMED);
     }
   if(next_state!=previous_state)
     {
      g_spike_monitors[index].state=next_state;
      g_spike_monitors[index].state_time=TimeCurrent();
      PersistSpikeMonitor(index);
      if(next_state==SPIKE_STATE_WATCH || next_state==SPIKE_STATE_DEVELOPING ||
         next_state==SPIKE_STATE_CONFIRMED || next_state==SPIKE_STATE_EXHAUSTED)
         g_potential_spike_count++;
     }
   string state_text=StringFormat("%s %d/100",SpikeStateName(g_spike_monitors[index].state),
                                  g_spike_monitors[index].score);
   int row=FindScannerRow(symbol);
   if(row>=0) g_scanner_rows[row].spike_text=state_text;
   if(new_bar && next_state==previous_state) PersistSpikeMonitor(index);
  }

void ScanSymbol(const string symbol,TradeCandidate &candidates[])
  {
   int row=EnsureScannerRow(symbol);
   BellySignal trend_signal;
   int trend_score=0;
   if(ScanLiveTrendSignal(0,symbol,trend_signal,trend_score) &&
      InpEnableTrendContinuationEntries && InpAutoTrading && !InpVisualOnly &&
      ((trend_signal.direction==BELLY_BUY && InpEnableBuy) ||
       (trend_signal.direction==BELLY_SELL && InpEnableSell)) &&
      SignalScoreAllowsTrading(trend_score) &&
      DirectionAllowedForSymbol(symbol,trend_signal.direction))
     {
      TradeCandidate trend_candidate;
      trend_candidate.symbol=symbol;
      trend_candidate.score=trend_score;
      trend_candidate.timeframe=PERIOD_M1;
      trend_candidate.signal=trend_signal;
      trend_candidate.zone.supply=trend_signal.direction==BELLY_SELL;
      trend_candidate.zone.lower=iLow(symbol,PERIOD_M1,1);
      trend_candidate.zone.upper=iHigh(symbol,PERIOD_M1,1);
      trend_candidate.zone.origin=trend_signal.bar_time;
      trend_candidate.zone.strength=trend_signal.strength;
      trend_candidate.zone.fresh=false;
      trend_candidate.zone.active=true;
      QueuePendingCandidate(trend_candidate);
      bool exists=false;
      for(int i=0;i<ArraySize(candidates);i++)
         if(SameCandidate(candidates[i],trend_candidate)) { exists=true; break; }
      if(!exists)
        {
         int size=ArraySize(candidates);
         if(ArrayResize(candidates,size+1)==size+1)
            CopyCandidate(candidates[size],trend_candidate);
        }
     }
   ENUM_TIMEFRAMES monitored_frames[5]={PERIOD_M1,PERIOD_M5,PERIOD_M15,PERIOD_M30,PERIOD_H1};
   for(int f=0;f<ArraySize(monitored_frames);f++)
      CheckDevelopingSpike(symbol,monitored_frames[f]);
   if(InpEntryTimeframe!=PERIOD_M1 && InpEntryTimeframe!=PERIOD_M5 &&
      InpEntryTimeframe!=PERIOD_M15 && InpEntryTimeframe!=PERIOD_M30 &&
      InpEntryTimeframe!=PERIOD_H1)
      CheckDevelopingSpike(symbol,InpEntryTimeframe);
   ScanAdditionalTimeframes(symbol,candidates);
   datetime current_bar=iTime(symbol,InpEntryTimeframe,0);
   if(current_bar<=0)
     {
      g_scanner_rows[row].status="SCANNING";
      g_scanner_rows[row].reason="No current candle timestamp; waiting for broker history/tick";
      return;
     }
   if(g_scanner_rows[row].bar_time==current_bar)
     {
      RefreshScannerRow(symbol,row);
      return;
     }
   datetime expected_bar=current_bar;
   BellySignal m15,h1;
   BellyZone m15_zones[],h1_zones[];
   MqlRates m15_rates[],h1_rates[];
   bool entry_data=GetSignal(symbol,InpEntryTimeframe,m15,m15_zones,m15_rates);
   bool confirmation_data=GetSignal(symbol,InpConfirmationTimeframe,h1,h1_zones,h1_rates);
   if(!entry_data)
     {
      g_scanner_rows[row].status="SCANNING";
      g_scanner_rows[row].reason="Waiting for enough entry-timeframe market history";
      g_last_reason=symbol+": "+g_scanner_rows[row].reason;
      return;
     }
   current_bar=m15_rates[0].time;
   if(current_bar<=0 || current_bar!=expected_bar)
     {
      g_scanner_rows[row].status="SCANNING";
      g_scanner_rows[row].reason="Waiting for synchronized, completed timeframe data";
      g_last_reason=symbol+": "+g_scanner_rows[row].reason;
      return;
     }
   g_scanner_rows[row].bar_time=current_bar;
   g_scanner_rows[row].h1_text=confirmation_data?
      DirectionText(h1.direction!=BELLY_NONE?h1.direction:
                    CompletedCandleDirection(h1_rates,ArraySize(h1_rates))):"Unavailable";
   g_scanner_rows[row].m15_text=DirectionText(m15.direction!=BELLY_NONE?m15.direction:
                                              CompletedCandleDirection(m15_rates,ArraySize(m15_rates)));
   g_scanner_rows[row].score=0;
   g_scanner_rows[row].reason="Waiting for a completed strategy signal";
   if(symbol==_Symbol)
     {
      if(m15.pattern!=PATTERN_NONE && InpDrawSignals)
        {
         string description=PatternName(m15.pattern)+" @ "+
                            TimeToString(m15.bar_time,TIME_DATE|TIME_MINUTES);
         if(m15.direction==BELLY_BUY) g_last_buy=description;
         else g_last_sell=description;
         g_last_signal_strength=m15.strength;
        }
     }
   ENUM_BELLY_DIRECTION h1_bias=confirmation_data?
      CompletedCandleDirection(h1_rates,ArraySize(h1_rates)):BELLY_NONE;
   if(InpEnableH1Confirmation && confirmation_data) CloseAgainstH1(symbol,h1.direction);
   BellySignal selected;
   selected.direction=BELLY_NONE;
   selected.strategy=SIGNAL_STRATEGY_NONE;
   BellyZone selected_zone;
   selected_zone.lower=0.0; selected_zone.upper=0.0;
   int selected_score=-1000;
   bool waiting_confirmation=false;
   string wait_status="";
   string wait_reason="";
   if(StrategyModeAllows(SIGNAL_STRATEGY_BELLY) &&
      (InpEntryTimeframe!=PERIOD_M15 || InpEnableM15Entries) &&
      m15.direction!=BELLY_NONE &&
      ((m15.direction==BELLY_BUY && InpEnableBuy) || (m15.direction==BELLY_SELL && InpEnableSell)))
     {
      bool holding_confirmation=TradeStyleForSignal(m15)!=TRADE_STYLE_HOLD ||
                               h1_bias==m15.direction;
      if((!InpEnableH1Confirmation ||
          (confirmation_data && H1Allows(m15.direction,h1))) && holding_confirmation)
        {
         int score=OpportunityScore(m15,symbol,m15_rates,h1.direction);
         if(score>selected_score)
           {
            selected=m15;
            selected_zone=m15_zones[m15.zone_index];
            selected_score=score;
           }
        }
      else waiting_confirmation=true;
     }
   BellySignal spike,anti;
   bool spike_data=LoadRates(symbol,InpEntryTimeframe,MathMax(InpZoneLookbackBars,80),m15_rates);
   double spike_atr=spike_data?MeanTrueRange(m15_rates,3,14):0.0;
   bool recent_spike=spike_data && SpikeCandle(m15_rates,ArraySize(m15_rates),2,spike_atr);
   bool spike_signal_found=false;
   bool anti_signal_found=false;
   if(spike_data && StrategyModeAllows(SIGNAL_STRATEGY_SPIKE) &&
      DetectSpikeSignal(m15_rates,ArraySize(m15_rates),spike) &&
      spike.direction!=BELLY_NONE)
     {
      spike_signal_found=true;
      bool holding_confirmation=TradeStyleForSignal(spike)!=TRADE_STYLE_HOLD ||
                               (confirmation_data && h1_bias==spike.direction);
      if((!InpSpikeRequireH1Direction ||
          (confirmation_data && h1_bias==spike.direction)) && holding_confirmation)
        {
         if((spike.direction==BELLY_BUY && InpEnableBuy) ||
            (spike.direction==BELLY_SELL && InpEnableSell))
           {
            int score=OpportunityScore(spike,symbol,m15_rates,h1_bias);
            BellyZone spike_zone;
            spike_zone.supply=spike.direction==BELLY_SELL;
            spike_zone.lower=m15_rates[1].low;
            spike_zone.upper=m15_rates[1].high;
            spike_zone.origin=spike.bar_time;
            spike_zone.strength=spike.strength;
            spike_zone.fresh=false;
            spike_zone.active=true;
            AddSignalCandidate(candidates,symbol,score,spike,spike_zone,InpEntryTimeframe);
            if(score>selected_score)
              {
               selected=spike;
               selected_score=score;
               selected_zone.lower=m15_rates[1].low;
               selected_zone.upper=m15_rates[1].high;
               selected_zone.supply=spike.direction==BELLY_SELL;
              }
           }
        }
      else waiting_confirmation=true;
     }
   if(recent_spike && StrategyModeAllows(SIGNAL_STRATEGY_SPIKE) && !spike_signal_found)
     {
      wait_status="WAITING FOR SPIKE CONFIRMATION";
      wait_reason="Abnormal candle detected; waiting for completed continuation candle";
     }
   if(spike_data && StrategyModeAllows(SIGNAL_STRATEGY_ANTI_SPIKE) &&
      DetectAntiSpikeSignal(m15_rates,ArraySize(m15_rates),anti) &&
      anti.direction!=BELLY_NONE)
     {
      anti_signal_found=true;
      bool holding_confirmation=TradeStyleForSignal(anti)!=TRADE_STYLE_HOLD ||
                                (confirmation_data && h1_bias==anti.direction);
      if((!InpAntiSpikeRequireH1Reversal ||
          (confirmation_data && h1_bias==anti.direction)) && holding_confirmation)
        {
         if((anti.direction==BELLY_BUY && InpEnableBuy) ||
            (anti.direction==BELLY_SELL && InpEnableSell))
           {
            int score=OpportunityScore(anti,symbol,m15_rates,h1_bias);
            BellyZone anti_zone;
            anti_zone.supply=anti.direction==BELLY_SELL;
            anti_zone.lower=m15_rates[1].low;
            anti_zone.upper=m15_rates[1].high;
            anti_zone.origin=anti.bar_time;
            anti_zone.strength=anti.strength;
            anti_zone.fresh=false;
            anti_zone.active=true;
            AddSignalCandidate(candidates,symbol,score,anti,anti_zone,InpEntryTimeframe);
            if(score>selected_score)
              {
               selected=anti;
               selected_score=score;
               selected_zone.lower=m15_rates[1].low;
               selected_zone.upper=m15_rates[1].high;
               selected_zone.supply=anti.direction==BELLY_SELL;
              }
           }
        }
      else waiting_confirmation=true;
     }
   if(recent_spike && StrategyModeAllows(SIGNAL_STRATEGY_ANTI_SPIKE) && !anti_signal_found &&
      wait_status=="")
     {
      wait_status="WAITING FOR ANTI-SPIKE REVERSAL";
      wait_reason="Abnormal candle detected; no confirmed reversal candle yet";
     }
   if(selected.direction==BELLY_NONE)
     {
      if(InpEntryTimeframe==PERIOD_M15 && !InpEnableM15Entries)
        {
         g_scanner_rows[row].status="NO TRADE";
         g_scanner_rows[row].reason="M15 entries are disabled in settings";
        }
      else if((m15.direction==BELLY_BUY && !InpEnableBuy) ||
              (m15.direction==BELLY_SELL && !InpEnableSell))
        {
         g_scanner_rows[row].status="NO TRADE";
         g_scanner_rows[row].reason="Signal direction is disabled in settings";
        }
      else
        {
         g_scanner_rows[row].status=wait_status!=""?wait_status:
                                    (waiting_confirmation?"WAITING FOR CONFIRMATION":"NO TRADE");
         g_scanner_rows[row].reason=wait_reason!=""?wait_reason:
            (waiting_confirmation?"Strategy signal detected but timeframe confirmation is missing":
             "No enabled strategy produced a confirmed entry");
        }
      g_last_reason=symbol+": "+g_scanner_rows[row].reason;
      return;
     }
   g_scanner_rows[row].strategy_text=StrategyName(selected.strategy);
   g_scanner_rows[row].direction=selected.direction;
   g_scanner_rows[row].m15_text=DirectionText(selected.direction);
   g_scanner_rows[row].signal_text=SignalName(selected);
   g_scanner_rows[row].signal_time=selected.bar_time;
   g_scanner_rows[row].signal_timeframe=InpEntryTimeframe;
   g_scanner_rows[row].zone_text=selected.strategy==SIGNAL_STRATEGY_BELLY?
                                 (selected_zone.supply?"Supply":"Demand"):"Spike range";
   g_latest_signal_description=SignalName(selected);
   g_latest_signal_symbol=symbol;
   g_latest_signal_strategy=selected.strategy;
   g_latest_signal_direction=selected.direction;
   g_latest_signal_price=ArraySize(m15_rates)>1?m15_rates[1].close:0.0;
   g_latest_signal_time=selected.bar_time;
   SendTradeEventNotification(
      StringFormat("CONFIRMED_%s_%d_%d_%I64d",symbol,(int)selected.strategy,
                   (int)selected.direction,(long)selected.bar_time),
      "SNIPER GURU FX - "+StrategyName(selected.strategy)+" SETUP CONFIRMED",
      StringFormat("Symbol: %s\nDirection: %s\nSignal: %s\nTimeframe: %s\n"
                   "Signal candle: %s\nStatus: awaiting trade permission and execution",
         symbol,selected.direction==BELLY_BUY?"BUY":"SELL",SignalName(selected),
         EnumToString(InpEntryTimeframe),
         TimeToString(selected.bar_time,TIME_DATE|TIME_MINUTES)));
   g_scanner_rows[row].status=selected.direction==BELLY_BUY?"BUY READY":"SELL READY";
   g_scanner_rows[row].score=selected_score;
   g_scanner_rows[row].reason="Confirmed opportunity; checking trade permissions";
   AddSignalCandidate(candidates,symbol,selected_score,selected,selected_zone,
                      InpEntryTimeframe);
   if(InpAutoTrading && !InpVisualOnly)
     {
      string reason;
      if(!TradingPermission(symbol,selected.direction,reason))
        {
         g_scanner_rows[row].reason=reason;
         g_scanner_rows[row].status=StatusFromReason(reason);
         Print(symbol," ",StrategyName(selected.strategy)," rejected: ",reason);
         return;
        }
     }
   else
     {
      g_scanner_rows[row].status="NO TRADE";
      g_scanner_rows[row].reason=InpVisualOnly?"Visual-only mode: order execution is disabled":
                                                 "Automatic trading is disabled";
      g_last_reason=symbol+": "+g_scanner_rows[row].reason;
      return;
     }
  }

void ScanAdditionalTimeframes(const string symbol,TradeCandidate &candidates[])
  {
   if(!InpEnableMultiTimeframeEntries || !InpAutoTrading || InpVisualOnly) return;
   ENUM_TIMEFRAMES frames[5]={PERIOD_M1,PERIOD_M5,PERIOD_M15,PERIOD_M30,PERIOD_H1};
   BellySignal confirmation;
   BellyZone confirmation_zones[];
   MqlRates confirmation_rates[];
   bool confirmation_data=GetSignal(symbol,InpConfirmationTimeframe,confirmation,
                                    confirmation_zones,confirmation_rates);
   ENUM_BELLY_DIRECTION h1_bias=confirmation_data?
      CompletedCandleDirection(confirmation_rates,ArraySize(confirmation_rates)):BELLY_NONE;
   for(int f=0;f<ArraySize(frames);f++)
     {
      ENUM_TIMEFRAMES timeframe=frames[f];
      if(timeframe==InpEntryTimeframe) continue;
      if(timeframe==PERIOD_M15 && !InpEnableM15Entries) continue;
      BellySignal signal;
      BellyZone zones[];
      MqlRates rates[];
      bool belly_data=GetSignal(symbol,timeframe,signal,zones,rates);
      if(belly_data && StrategyModeAllows(SIGNAL_STRATEGY_BELLY) &&
         signal.direction!=BELLY_NONE &&
         ((signal.direction==BELLY_BUY && InpEnableBuy) ||
          (signal.direction==BELLY_SELL && InpEnableSell)))
        {
         bool holding_ok=TradeStyleForSignal(signal)!=TRADE_STYLE_HOLD ||
                         h1_bias==signal.direction;
         bool confirmation_ok=!InpEnableH1Confirmation ||
                              (confirmation_data && H1Allows(signal.direction,confirmation));
         if(holding_ok && confirmation_ok && signal.zone_index>=0 &&
            signal.zone_index<ArraySize(zones))
           {
            int score=OpportunityScore(signal,symbol,rates,h1_bias);
            score+=HigherTimeframeContextBonus(symbol,signal.direction);
            AddSignalCandidate(candidates,symbol,score,signal,zones[signal.zone_index],
                               timeframe);
           }
        }
      MqlRates spike_rates[];
      if(!LoadRates(symbol,timeframe,MathMax(InpZoneLookbackBars,80),spike_rates)) continue;
      for(int strategy_index=0;strategy_index<2;strategy_index++)
        {
         ENUM_SIGNAL_STRATEGY strategy=strategy_index==0?
            SIGNAL_STRATEGY_SPIKE:SIGNAL_STRATEGY_ANTI_SPIKE;
         if(!StrategyModeAllows(strategy)) continue;
         BellySignal spike_signal;
         bool detected=strategy==SIGNAL_STRATEGY_SPIKE?
            DetectSpikeSignal(spike_rates,ArraySize(spike_rates),spike_signal):
            DetectAntiSpikeSignal(spike_rates,ArraySize(spike_rates),spike_signal);
         if(!detected || spike_signal.direction==BELLY_NONE ||
            (spike_signal.direction==BELLY_BUY && !InpEnableBuy) ||
            (spike_signal.direction==BELLY_SELL && !InpEnableSell)) continue;
         bool required_confirmation=strategy==SIGNAL_STRATEGY_SPIKE?
            InpSpikeRequireH1Direction:InpAntiSpikeRequireH1Reversal;
         if(required_confirmation &&
            (!confirmation_data || h1_bias!=spike_signal.direction)) continue;
         if(TradeStyleForSignal(spike_signal)==TRADE_STYLE_HOLD &&
            h1_bias!=spike_signal.direction) continue;
         BellyZone spike_zone;
         spike_zone.supply=spike_signal.direction==BELLY_SELL;
         spike_zone.lower=spike_rates[1].low;
         spike_zone.upper=spike_rates[1].high;
         spike_zone.origin=spike_signal.bar_time;
         spike_zone.strength=spike_signal.strength;
         spike_zone.fresh=false;
         spike_zone.active=true;
         int score=OpportunityScore(spike_signal,symbol,spike_rates,h1_bias);
         score+=HigherTimeframeContextBonus(symbol,spike_signal.direction);
         AddSignalCandidate(candidates,symbol,score,spike_signal,spike_zone,timeframe);
        }
     }
  }

void ExecuteCandidates(TradeCandidate &candidates[])
  {
   if(!InpAutoTrading || InpVisualOnly) return;
   for(int i=0;i<ArraySize(candidates)-1;i++)
      for(int j=i+1;j<ArraySize(candidates);j++)
         if(candidates[j].score>candidates[i].score)
           {
            TradeCandidate temp;
            CopyCandidate(temp,candidates[i]);
            CopyCandidate(candidates[i],candidates[j]);
            CopyCandidate(candidates[j],temp);
           }
   for(int i=0;i<ArraySize(candidates);i++)
     {
      string symbol=candidates[i].symbol;
      ENUM_TIMEFRAMES timeframe=candidates[i].timeframe;
      BellySignal signal=candidates[i].signal;
      BellyZone zone=candidates[i].zone;
      int candidate_row=FindScannerRow(symbol);
      if(candidate_row>=0)
        {
         g_scanner_rows[candidate_row].signal_timeframe=timeframe;
         g_scanner_rows[candidate_row].strategy_text=StrategyName(signal.strategy);
         g_scanner_rows[candidate_row].direction=signal.direction;
         g_scanner_rows[candidate_row].signal_text=SignalName(signal);
         g_scanner_rows[candidate_row].signal_time=signal.bar_time;
        }
      string success_key=SignalSuccessKey(candidates[i]);
      if(GlobalVariableCheck(success_key))
        {
         RemovePendingCandidate(candidates[i]);
         continue;
        }
      if(PendingCandidateExpired(candidates[i]))
        {
         int expired_row=FindScannerRow(symbol);
         if(signal.strategy==SIGNAL_STRATEGY_SPIKE ||
            signal.strategy==SIGNAL_STRATEGY_ANTI_SPIKE)
           {
            datetime monitor_bar=iTime(symbol,timeframe,0);
            SetSpikeState(symbol,timeframe,SPIKE_STATE_EXPIRED,signal.direction,
               signal.strength,monitor_bar>0?monitor_bar:signal.bar_time);
           }
         if(expired_row>=0)
           {
            g_scanner_rows[expired_row].status="NO TRADE";
            g_scanner_rows[expired_row].reason="Signal expired before broker execution";
           }
         RemovePendingCandidate(candidates[i]);
         continue;
        }
      int m1_signal_shift=iBarShift(symbol,PERIOD_M1,signal.bar_time,true);
      if(timeframe!=PERIOD_M1 || m1_signal_shift!=1)
        {
         int row=FindScannerRow(symbol);
         if(row>=0)
           {
            g_scanner_rows[row].status="NO TRADE";
            g_scanner_rows[row].reason=
               "Execution window passed; entry is allowed only on the first M1 candle after signal close";
           }
         RemovePendingCandidate(candidates[i]);
         continue;
        }
      bool predictive_entry=(signal.strategy==SIGNAL_STRATEGY_SPIKE ||
                             signal.strategy==SIGNAL_STRATEGY_ANTI_SPIKE) &&
                            InpEnablePredictiveSpikeEntries &&
                            PredictiveSpikeEntryAllowed(symbol,timeframe);
      if((!SignalScoreAllowsTrading(candidates[i].score) && !predictive_entry) ||
         !DirectionAllowedForSymbol(symbol,signal.direction))
        {
         RemovePendingCandidate(candidates[i]);
         continue;
        }
      int signal_shift=iBarShift(symbol,timeframe,signal.bar_time,true);
      MqlRates rates[];
      if(!LoadRates(symbol,timeframe,MathMax(InpZoneLookbackBars,80),rates))
        {
         int row=FindScannerRow(symbol);
         if(row>=0)
           {
            g_scanner_rows[row].status="SCANNING";
            g_scanner_rows[row].reason="Execution canceled: entry-timeframe data unavailable";
           }
         continue;
        }
      if(signal.strategy==SIGNAL_STRATEGY_BELLY &&
         signal.pattern==PATTERN_NONE && InpEnableTrendContinuationEntries)
        {
         if(!TrendSignalStillValid(symbol,timeframe,signal))
           {
            int row=FindScannerRow(symbol);
            if(row>=0)
              {
               g_scanner_rows[row].status="NO TRADE";
               g_scanner_rows[row].reason="Trend setup failed completed-candle revalidation";
              }
            RemovePendingCandidate(candidates[i]);
            continue;
           }
         zone.lower=rates[1].low;
         zone.upper=rates[1].high;
         zone.origin=signal.bar_time;
        }
      else if(signal.strategy==SIGNAL_STRATEGY_BELLY)
        {
         BellySignal latest,h1;
         BellyZone zones[],h1_zones[];
         MqlRates latest_rates[],h1_rates[];
         bool signal_data=GetSignal(symbol,timeframe,latest,zones,latest_rates,signal_shift);
         bool h1_data=GetSignal(symbol,InpConfirmationTimeframe,h1,h1_zones,h1_rates);
         bool holding_confirmation=signal_data &&
            (TradeStyleForSignal(latest)!=TRADE_STYLE_HOLD ||
             (h1_data && CompletedCandleDirection(h1_rates,ArraySize(h1_rates))==latest.direction));
         if(!signal_data || (InpEnableH1Confirmation && !h1_data) ||
            !holding_confirmation)
           {
            int row=FindScannerRow(symbol);
            if(row>=0)
              {
               g_scanner_rows[row].status="SCANNING";
               g_scanner_rows[row].reason="Execution waiting: entry or H1 history is unavailable";
              }
            continue;
           }
         if(latest.bar_time!=signal.bar_time || latest.direction!=signal.direction)
           {
            int row=FindScannerRow(symbol);
            if(row>=0)
              {
               g_scanner_rows[row].status="NO TRADE";
               g_scanner_rows[row].reason="Pending signal invalidated by updated closed-candle data";
              }
            RemovePendingCandidate(candidates[i]);
            continue;
           }
         if(InpEnableH1Confirmation && !H1Allows(latest.direction,h1))
           {
            int row=FindScannerRow(symbol);
            if(row>=0)
              {
               g_scanner_rows[row].status="WAITING FOR CONFIRMATION";
               g_scanner_rows[row].reason="Pending signal awaits the configured H1 confirmation";
              }
            continue;
           }
         signal=latest;
         zone=zones[latest.zone_index];
        }
      else
        {
         BellySignal latest;
         MqlRates signal_rates[];
         bool loaded_signal_rates=LoadRates(symbol,timeframe,
              MathMax(InpZoneLookbackBars,80),signal_rates,signal_shift-1);
         if(!loaded_signal_rates)
           {
            int row=FindScannerRow(symbol);
            if(row>=0)
              {
               g_scanner_rows[row].status="SCANNING";
               g_scanner_rows[row].reason="Execution waiting: signal-candle history is unavailable";
              }
            continue;
           }
         bool detected=signal.strategy==SIGNAL_STRATEGY_SPIKE?
                        DetectSpikeSignal(signal_rates,ArraySize(signal_rates),latest):
                        DetectAntiSpikeSignal(signal_rates,ArraySize(signal_rates),latest);
         if(!detected || latest.direction!=signal.direction ||
            latest.bar_time!=signal.bar_time)
           {
            datetime monitor_bar=iTime(symbol,timeframe,0);
            SetSpikeState(symbol,timeframe,SPIKE_STATE_INVALIDATED,signal.direction,
               signal.strength,monitor_bar>0?monitor_bar:signal.bar_time);
            int row=FindScannerRow(symbol);
            if(row>=0)
              {
               g_scanner_rows[row].status="NO TRADE";
               g_scanner_rows[row].reason="Pending spike signal invalidated by candle revalidation";
              }
            RemovePendingCandidate(candidates[i]);
            continue;
           }
         MqlRates h1_rates[];
         bool h1_data=LoadRates(symbol,InpConfirmationTimeframe,40,h1_rates);
         ENUM_BELLY_DIRECTION h1_bias=h1_data?
            CompletedCandleDirection(h1_rates,ArraySize(h1_rates)):BELLY_NONE;
         bool holding_confirmation=TradeStyleForSignal(latest)!=TRADE_STYLE_HOLD ||
                                   (h1_data && h1_bias==latest.direction);
         if(signal.strategy==SIGNAL_STRATEGY_SPIKE && InpSpikeRequireH1Direction &&
            (!h1_data || h1_bias!=latest.direction))
           {
            int row=FindScannerRow(symbol);
            if(row>=0)
              {
               g_scanner_rows[row].status="WAITING FOR CONFIRMATION";
               g_scanner_rows[row].reason="H1 spike-direction confirmation lost before execution";
              }
            continue;
           }
         if(!holding_confirmation)
           {
            int row=FindScannerRow(symbol);
            if(row>=0)
              {
               g_scanner_rows[row].status="WAITING FOR CONFIRMATION";
               g_scanner_rows[row].reason="Holding trade requires aligned higher-timeframe direction";
              }
            continue;
           }
         if(signal.strategy==SIGNAL_STRATEGY_ANTI_SPIKE && InpAntiSpikeRequireH1Reversal &&
            (!h1_data || h1_bias!=latest.direction))
           {
            int row=FindScannerRow(symbol);
            if(row>=0)
              {
               g_scanner_rows[row].status="WAITING FOR CONFIRMATION";
               g_scanner_rows[row].reason="H1 reversal confirmation lost before execution";
              }
            continue;
           }
         signal=latest;
         zone.lower=signal_rates[1].low;
         zone.upper=signal_rates[1].high;
        }
      bool executed=PlaceSignalTrade(symbol,timeframe,signal,rates);
      if(!executed)
         Print(symbol," ",StrategyName(signal.strategy)," entry rejected: ",g_last_reason);
      else
         g_confirmed_entry_count++;
      if(executed && (signal.strategy==SIGNAL_STRATEGY_SPIKE ||
                      signal.strategy==SIGNAL_STRATEGY_ANTI_SPIKE))
        {
         datetime monitor_bar=iTime(symbol,timeframe,0);
         int monitor_index=FindSpikeMonitor(symbol,timeframe);
         int monitor_score=monitor_index>=0?
                           g_spike_monitors[monitor_index].score:signal.strength;
         SetSpikeState(symbol,timeframe,SPIKE_STATE_TRADE_EXECUTED,signal.direction,
                       monitor_score,monitor_bar>0?monitor_bar:signal.bar_time);
        }
      int row=FindScannerRow(symbol);
      if(row>=0)
        {
         if(executed)
           {
            GlobalVariableSet(success_key,(double)TimeCurrent());
            RemovePendingCandidate(candidates[i]);
            g_scanner_rows[row].status=signal.direction==BELLY_BUY?"BUY OPEN":"SELL OPEN";
            g_scanner_rows[row].reason=g_last_reason;
            g_scanner_rows[row].execution_order=g_latest_execution.order;
            g_scanner_rows[row].execution_deal=g_latest_execution.deal;
            g_scanner_rows[row].execution_position=g_latest_execution.position_id;
            g_scanner_rows[row].execution_price=g_latest_execution.entry;
            g_scanner_rows[row].execution_stop=g_latest_execution.stop;
            g_scanner_rows[row].execution_target=g_latest_execution.target;
            g_scanner_rows[row].execution_target1=g_latest_execution.target1;
            g_scanner_rows[row].execution_target2=g_latest_execution.target2;
            g_scanner_rows[row].execution_volume=g_latest_execution.volume;
            g_scanner_rows[row].execution_time=g_latest_execution.time;
           }
         else g_scanner_rows[row].status=StatusFromReason(g_last_reason);
         g_scanner_rows[row].reason=g_last_reason;
        }
      else if(executed)
        {
         GlobalVariableSet(success_key,(double)TimeCurrent());
         RemovePendingCandidate(candidates[i]);
        }
     }
  }

void ScanMarkets()
  {
   if(!TerminalInfoInteger(TERMINAL_CONNECTED))
     {
      g_scan_running=false;
      g_last_scan_time=TimeCurrent();
      g_last_reason="Broker connection unavailable; scanning will resume after reconnection";
      return;
     }
   TradeCandidate candidates[];
   ArrayResize(candidates,ArraySize(g_pending_candidates));
   for(int i=0;i<ArraySize(g_pending_candidates);i++)
      CopyCandidate(candidates[i],g_pending_candidates[i]);
   bool selected_only=InpScanMarketWatchOnly;
   int total=SymbolsTotal(selected_only);
   if(total<=0)
     {
      g_scan_running=false;
      g_last_scan_time=TimeCurrent();
      g_last_scanned_count=0;
      return;
     }
   int budget=InpEnableMultiSymbolScanning?MathMax(1,InpSymbolsPerTimer):1;
   if(!InpAutomaticMarketDiscovery || !InpEnableMultiSymbolScanning)
     {
      ScanSymbol(_Symbol,candidates);
      for(int i=PositionsTotal()-1;i>=0;i--)
        {
         ulong ticket=PositionGetTicket(i);
         if(ticket==0 || (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
         string symbol=PositionGetString(POSITION_SYMBOL);
         if(symbol!="" && symbol!=_Symbol && FindScannerRow(symbol)<0 &&
            SymbolSelect(symbol,true))
            ScanSymbol(symbol,candidates);
        }
      ExecuteCandidates(candidates);
      g_scan_running=false;
      g_last_scan_time=TimeCurrent();
      g_last_scanned_count=ArraySize(g_scanner_rows);
      return;
     }
   g_scan_running=true;
   int visited=0;
   while(visited<budget)
     {
      if(g_scan_cursor>=total) g_scan_cursor=0;
      string symbol=SymbolsTotal(selected_only)>0?SymbolName(g_scan_cursor,selected_only):"";
      g_scan_cursor++;
      visited++;
      if(symbol=="") continue;
      bool eligible=IsEligibleSymbol(symbol,!selected_only);
      bool held=CountOurPositions(symbol)>0;
      if(!eligible && !held) continue;
      if(held) SymbolSelect(symbol,true);
      ScanSymbol(symbol,candidates);
     }
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      string symbol=PositionGetString(POSITION_SYMBOL);
      if(symbol=="" || FindScannerRow(symbol)>=0) continue;
      if(SymbolSelect(symbol,true)) ScanSymbol(symbol,candidates);
     }
   ExecuteCandidates(candidates);
   g_scan_running=false;
   g_last_scan_time=TimeCurrent();
   g_last_scanned_count=ArraySize(g_scanner_rows);
  }

void ScannerTradeStats(int &buy_positions,int &sell_positions,int &closed_today,
                       double &daily_pnl)
  {
   buy_positions=0;
   sell_positions=0;
   closed_today=0;
   double realized=0.0,floating=0.0;
   if(TodayStats(realized,floating)) daily_pnl=realized+floating;
   else daily_pnl=0.0;
   MqlDateTime now;
   TimeToStruct(TimeCurrent(),now);
   now.hour=0; now.min=0; now.sec=0;
   if(!HistorySelect(StructToTime(now),TimeCurrent())) return;
   for(int i=0;i<HistoryDealsTotal();i++)
     {
      ulong deal=HistoryDealGetTicket(i);
      if(deal==0 || (ulong)HistoryDealGetInteger(deal,DEAL_MAGIC)!=InpMagicNumber) continue;
      ENUM_DEAL_ENTRY entry=(ENUM_DEAL_ENTRY)HistoryDealGetInteger(deal,DEAL_ENTRY);
      if(entry==DEAL_ENTRY_OUT || entry==DEAL_ENTRY_OUT_BY) closed_today++;
     }
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      if((ENUM_POSITION_TYPE)PositionGetInteger(POSITION_TYPE)==POSITION_TYPE_BUY) buy_positions++;
      else sell_positions++;
     }
  }

void SetDashboardLabel(const string name,const string text,const int x,const int y,
                       const color text_color,const int width=100)
  {
   if(ObjectFind(0,name)<0) ObjectCreate(0,name,OBJ_LABEL,0,0,0);
   ObjectSetInteger(0,name,OBJPROP_CORNER,CORNER_LEFT_UPPER);
   ObjectSetInteger(0,name,OBJPROP_XDISTANCE,x);
   ObjectSetInteger(0,name,OBJPROP_YDISTANCE,y);
   ObjectSetInteger(0,name,OBJPROP_COLOR,text_color);
   ObjectSetInteger(0,name,OBJPROP_FONTSIZE,8);
   ObjectSetInteger(0,name,OBJPROP_SELECTABLE,false);
   ObjectSetInteger(0,name,OBJPROP_HIDDEN,true);
   ObjectSetInteger(0,name,OBJPROP_ZORDER,1);
   ObjectSetString(0,name,OBJPROP_FONT,"Consolas");
   ObjectSetString(0,name,OBJPROP_TEXT,StringSubstr(text,0,width));
  }

void SetDashboardButton(const string name,const string text,const int x,const int y)
  {
   if(ObjectFind(0,name)<0) ObjectCreate(0,name,OBJ_BUTTON,0,0,0);
   ObjectSetInteger(0,name,OBJPROP_CORNER,CORNER_LEFT_UPPER);
   ObjectSetInteger(0,name,OBJPROP_XDISTANCE,x);
   ObjectSetInteger(0,name,OBJPROP_YDISTANCE,y-2);
   ObjectSetInteger(0,name,OBJPROP_XSIZE,68);
   ObjectSetInteger(0,name,OBJPROP_YSIZE,17);
   ObjectSetInteger(0,name,OBJPROP_COLOR,clrDodgerBlue);
   ObjectSetInteger(0,name,OBJPROP_BGCOLOR,clrWhiteSmoke);
   ObjectSetInteger(0,name,OBJPROP_BORDER_COLOR,clrGray);
   ObjectSetInteger(0,name,OBJPROP_FONTSIZE,8);
   ObjectSetInteger(0,name,OBJPROP_SELECTABLE,false);
   ObjectSetInteger(0,name,OBJPROP_HIDDEN,true);
   ObjectSetInteger(0,name,OBJPROP_ZORDER,2);
   ObjectSetString(0,name,OBJPROP_FONT,"Consolas");
   ObjectSetString(0,name,OBJPROP_TEXT,text);
  }

void DrawTradeInfoPanel()
  {
   string box=g_prefix+"TRADE_PANEL_BG";
   string label=g_prefix+"TRADE_PANEL_TEXT";
   if(!InpShowTradeInfoPanel)
     {
      ObjectDelete(0,box);
      ObjectDelete(0,label);
      return;
     }
   if(g_latest_execution.valid)
     {
      g_latest_execution.position_open=false;
      g_latest_execution.floating=0.0;
      for(int i=PositionsTotal()-1;i>=0;i--)
        {
         ulong ticket=PositionGetTicket(i);
         if(ticket==0 || (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber ||
            PositionGetString(POSITION_SYMBOL)!=g_latest_execution.symbol) continue;
         if(g_latest_execution.position_id>0 &&
            (ulong)PositionGetInteger(POSITION_IDENTIFIER)!=g_latest_execution.position_id) continue;
         g_latest_execution.position_ticket=ticket;
         g_latest_execution.entry=PositionGetDouble(POSITION_PRICE_OPEN);
         g_latest_execution.stop=PositionGetDouble(POSITION_SL);
         g_latest_execution.target=PositionGetDouble(POSITION_TP);
         g_latest_execution.volume=PositionGetDouble(POSITION_VOLUME);
         g_latest_execution.floating=PositionGetDouble(POSITION_PROFIT)+
                                     PositionGetDouble(POSITION_SWAP);
         g_latest_execution.position_open=true;
         break;
        }
     }
   if(ObjectFind(0,box)<0) ObjectCreate(0,box,OBJ_RECTANGLE_LABEL,0,0,0);
   ObjectSetInteger(0,box,OBJPROP_CORNER,CORNER_RIGHT_UPPER);
   ObjectSetInteger(0,box,OBJPROP_XDISTANCE,10);
   ObjectSetInteger(0,box,OBJPROP_YDISTANCE,8);
   ObjectSetInteger(0,box,OBJPROP_XSIZE,390);
   ObjectSetInteger(0,box,OBJPROP_YSIZE,172);
   ObjectSetInteger(0,box,OBJPROP_BGCOLOR,clrWhiteSmoke);
   ObjectSetInteger(0,box,OBJPROP_BORDER_COLOR,clrSlateGray);
   ObjectSetInteger(0,box,OBJPROP_BACK,false);
   ObjectSetInteger(0,box,OBJPROP_SELECTABLE,false);
   ObjectSetInteger(0,box,OBJPROP_HIDDEN,true);
   ObjectSetInteger(0,box,OBJPROP_ZORDER,4);
   if(ObjectFind(0,label)<0) ObjectCreate(0,label,OBJ_LABEL,0,0,0);
   ObjectSetInteger(0,label,OBJPROP_CORNER,CORNER_RIGHT_UPPER);
   ObjectSetInteger(0,label,OBJPROP_XDISTANCE,20);
   ObjectSetInteger(0,label,OBJPROP_YDISTANCE,15);
   ObjectSetInteger(0,label,OBJPROP_COLOR,clrMidnightBlue);
   ObjectSetInteger(0,label,OBJPROP_FONTSIZE,9);
   ObjectSetInteger(0,label,OBJPROP_SELECTABLE,false);
   ObjectSetInteger(0,label,OBJPROP_HIDDEN,true);
   ObjectSetInteger(0,label,OBJPROP_ZORDER,5);
   ObjectSetString(0,label,OBJPROP_FONT,"Consolas");
   string signal_symbol=g_latest_signal_symbol==""?"None":g_latest_signal_symbol;
   string signal_direction=g_latest_signal_direction==BELLY_BUY?"BUY":
                           (g_latest_signal_direction==BELLY_SELL?"SELL":"None");
   string signal_line=StringFormat("LATEST SIGNAL: %s | %s | %s %s | %s %s",
      signal_symbol,StrategyName(g_latest_signal_strategy),signal_direction,
      g_latest_signal_description,EnumToString(InpEntryTimeframe),
      g_latest_signal_time>0?TimeToString(g_latest_signal_time,TIME_DATE|TIME_MINUTES):"n/a");
   if(g_latest_signal_time>0 && g_latest_signal_price>0.0)
      signal_line+=" | price "+DoubleToString(g_latest_signal_price,
                         (int)SymbolInfoInteger(g_latest_signal_symbol,SYMBOL_DIGITS));
   else if(g_latest_signal_time>0)
      signal_line+=" | price unavailable";
   string trade_line="LATEST EXECUTED TRADE: None";
   if(g_latest_execution.valid)
     {
      int digits=(int)SymbolInfoInteger(g_latest_execution.symbol,SYMBOL_DIGITS);
      trade_line=StringFormat("LATEST EXECUTED TRADE: %s %s | %s %s | entry %s | SL %s",
         g_latest_execution.symbol,
         g_latest_execution.direction==BELLY_BUY?"BUY":"SELL",
         StrategyName(g_latest_execution.strategy),
         TradeStyleName(g_latest_execution.style),
         DoubleToString(g_latest_execution.entry,digits),
         DoubleToString(g_latest_execution.stop,digits));
      trade_line+=StringFormat("\nTP1 %s | TP2 %s | TP3 %s",
         DoubleToString(g_latest_execution.target1,digits),
         DoubleToString(g_latest_execution.target2,digits),
         DoubleToString(g_latest_execution.target,digits));
      trade_line+=StringFormat("\nVolume %s | P/L %.2f | position ticket %I64u | %s",
         DoubleToString(g_latest_execution.volume,8),g_latest_execution.floating,
         g_latest_execution.position_ticket,
         g_latest_execution.position_open?"OPEN":"CLOSED");
      trade_line+=StringFormat("\nOrder %I64u | deal %I64u | position ID %I64u | %s",
         g_latest_execution.order,g_latest_execution.deal,g_latest_execution.position_id,
         TimeToString(g_latest_execution.time,TIME_DATE|TIME_SECONDS));
      trade_line+=StringFormat("\nSignal candle %s | broker retcode %u",
         g_latest_execution.signal_bar_time>0?
            TimeToString(g_latest_execution.signal_bar_time,TIME_DATE|TIME_MINUTES):"unavailable",
         g_latest_execution.retcode);
     }
   string text="SNIPER GURU FX - TRADE INFORMATION\n"+signal_line+"\n"+trade_line+
               "\nEXECUTION DIAGNOSTIC: "+g_last_reason;
   ObjectSetString(0,label,OBJPROP_TEXT,text);
  }

color StatusColor(const string status)
  {
   if(status=="BUY READY" || status=="BUY OPEN") return clrForestGreen;
   if(status=="SELL READY" || status=="SELL OPEN") return clrFireBrick;
   if(status=="SPREAD TOO HIGH" || status=="RISK LIMIT REACHED" || status=="TRADING DISABLED")
      return clrDarkOrange;
   if(StringFind(status,"WAITING FOR")>=0 || status=="SCANNING") return clrDarkGoldenrod;
   return clrDimGray;
  }

int CountReadyOpportunities()
  {
   int count=0;
   for(int i=0;i<ArraySize(g_scanner_rows);i++)
      if(g_scanner_rows[i].status=="BUY READY" || g_scanner_rows[i].status=="SELL READY")
         count++;
   return count;
  }

void DrawScannerDashboard()
  {
   if(!InpShowScannerDashboard)
     {
      for(int i=ObjectsTotal(0)-1;i>=0;i--)
        {
         string name=ObjectName(0,i);
         if(StringFind(name,g_prefix+"SCAN_")==0) ObjectDelete(0,name);
        }
      return;
     }
   string header=g_prefix+"SCAN_HEADER";
   int buy_positions=0,sell_positions=0,closed_today=0;
   double daily_pnl=0.0;
   ScannerTradeStats(buy_positions,sell_positions,closed_today,daily_pnl);
   string terminal_status=TerminalInfoInteger(TERMINAL_CONNECTED)?"CONNECTED":"OFFLINE";
   string permission_status=TerminalInfoInteger(TERMINAL_TRADE_ALLOWED) &&
      AccountInfoInteger(ACCOUNT_TRADE_ALLOWED)?"TRADE ON":"TRADE OFF";
   SetDashboardLabel(header,StringFormat("SNIPER GURU FX | %s / %s | symbols %d | spike warnings %d | confirmed %d | opportunities %d | open %d (B%d/S%d) | scalp %d intraday %d hold %d | closed %d | day P/L %.2f | equity %.2f | %s",
                     g_scan_running?"SCANNING":"READY",terminal_status,g_last_scanned_count,
                     g_potential_spike_count,g_confirmed_entry_count,
                     CountReadyOpportunities(),buy_positions+sell_positions,buy_positions,sell_positions,
                     CountPositionsWithCommentToken("SCALP"),
                     CountPositionsWithCommentToken("INTRADAY"),
                     CountPositionsWithCommentToken("HOLD"),
                     closed_today,daily_pnl,AccountInfoDouble(ACCOUNT_EQUITY),
                     TimeToString(g_last_scan_time,TIME_SECONDS)+" | "+permission_status),
                     10,145,clrNavy,210);
   int columns[7]={10,82,150,210,270,390,520};
   string titles[7]={"SYMBOL","STRATEGY","H1",EnumToString(InpEntryTimeframe),
                     "SIGNAL / ZONE","STATUS","SCORE"};
   for(int col=0;col<7;col++)
      SetDashboardLabel(g_prefix+"SCAN_COL_"+IntegerToString(col),titles[col],
                        columns[col],164,clrNavy,22);
   int total=ArraySize(g_scanner_rows);
   int shown=MathMin(total,MathMax(1,InpDashboardMaximumRows));
   for(int i=0;i<total;i++)
     {
      ENUM_BELLY_DIRECTION position=OpenPositionDirection(g_scanner_rows[i].symbol);
      if(position!=BELLY_NONE)
         g_scanner_rows[i].status=position==BELLY_BUY?"BUY OPEN":"SELL OPEN";
      else if(g_scanner_rows[i].status=="BUY OPEN" || g_scanner_rows[i].status=="SELL OPEN")
         g_scanner_rows[i].status="NO TRADE";
     }
   bool selected[];
   ArrayResize(selected,total);
   ArrayInitialize(selected,false);
   ArrayResize(g_dashboard_symbol_rows,shown);
   for(int display=0;display<shown;display++)
     {
      int row=-1;
      for(int i=0;i<total;i++)
         if(!selected[i] && (row<0 || g_scanner_rows[i].score>g_scanner_rows[row].score))
            row=i;
      if(row<0) break;
      selected[row]=true;
      g_dashboard_symbol_rows[display]=row;
      int y=182+display*18;
      string suffix=IntegerToString(display);
      SetDashboardButton(g_prefix+"SCAN_SYMBOL_"+suffix,g_scanner_rows[row].symbol,columns[0],y);
      SetDashboardLabel(g_prefix+"SCAN_STRATEGY_"+suffix,g_scanner_rows[row].strategy_text,
                        columns[1],y,clrBlack,12);
      SetDashboardLabel(g_prefix+"SCAN_H1_"+suffix,g_scanner_rows[row].h1_text,
                        columns[2],y,clrBlack,12);
      SetDashboardLabel(g_prefix+"SCAN_M15_"+suffix,g_scanner_rows[row].m15_text,
                        columns[3],y,clrBlack,12);
      SetDashboardLabel(g_prefix+"SCAN_SIGNAL_"+suffix,g_scanner_rows[row].signal_text+" / "+
                        g_scanner_rows[row].zone_text,columns[4],y,clrBlack,22);
      if(g_scanner_rows[row].signal_time>0)
         ObjectSetString(0,g_prefix+"SCAN_SIGNAL_"+suffix,OBJPROP_TOOLTIP,
                         TimeToString(g_scanner_rows[row].signal_time,TIME_DATE|TIME_MINUTES));
      string visible_status=g_scanner_rows[row].status;
      if(g_scanner_rows[row].spike_text!="NORMAL")
         visible_status+=" | "+g_scanner_rows[row].spike_text;
      SetDashboardLabel(g_prefix+"SCAN_STATUS_"+suffix,visible_status,
                        columns[5],y,StatusColor(g_scanner_rows[row].status),23);
      SetDashboardLabel(g_prefix+"SCAN_SCORE_"+suffix,IntegerToString(g_scanner_rows[row].score),
                        columns[6],y,clrBlack,5);
      string tooltip=g_scanner_rows[row].reason;
      for(int monitor=0;monitor<ArraySize(g_spike_monitors);monitor++)
         if(g_spike_monitors[monitor].symbol==g_scanner_rows[row].symbol)
            tooltip+=StringFormat("\nSpike %s: %s, score %d/100, since %s",
               EnumToString(g_spike_monitors[monitor].timeframe),
               SpikeStateName(g_spike_monitors[monitor].state),
               g_spike_monitors[monitor].score,
               g_spike_monitors[monitor].state_time>0?
                  TimeToString(g_spike_monitors[monitor].state_time,TIME_DATE|TIME_SECONDS):
                  "not active");
      MqlTick diagnostic_tick;
      double diagnostic_point=SymbolInfoDouble(g_scanner_rows[row].symbol,SYMBOL_POINT);
      bool diagnostic_quote=SymbolInfoTick(g_scanner_rows[row].symbol,diagnostic_tick) &&
                            diagnostic_tick.bid>0.0 && diagnostic_tick.ask>0.0;
      string diagnostic_price=diagnostic_quote?
         DoubleToString(diagnostic_tick.bid,(int)SymbolInfoInteger(
            g_scanner_rows[row].symbol,SYMBOL_DIGITS)):"Unavailable";
      string diagnostic_spread=diagnostic_quote && diagnostic_point>0.0?
         DoubleToString((diagnostic_tick.ask-diagnostic_tick.bid)/diagnostic_point,1):
         "Unavailable";
      tooltip+=StringFormat("\nData: %s | Price: %s | Timeframe: %s | Spread: %s points",
         diagnostic_quote?"available":"unavailable",diagnostic_price,
         EnumToString(g_scanner_rows[row].signal_timeframe),diagnostic_spread);
      if(g_scanner_rows[row].direction!=BELLY_NONE)
        {
         string permission_reason;
         bool permission_ok=TradingPermission(g_scanner_rows[row].symbol,
            g_scanner_rows[row].direction,permission_reason);
         tooltip+=StringFormat("\nTrade permission: %s%s",
            permission_ok?"passed":"failed",
            permission_ok?"":" - "+permission_reason);
        }
      tooltip+=StringFormat("\nTerminal trading: %s | EA auto-trading: %s",
         (TerminalInfoInteger(TERMINAL_TRADE_ALLOWED) &&
          AccountInfoInteger(ACCOUNT_TRADE_ALLOWED))?"enabled":"disabled",
         InpAutoTrading && !InpVisualOnly?"enabled":"disabled");
      if(g_scanner_rows[row].execution_deal>0)
         tooltip+=StringFormat("\nExecuted %s @ %s | SL %s | TP1 %s | TP2 %s | TP3 %s | volume %s | order %I64u | deal %I64u",
            TimeToString(g_scanner_rows[row].execution_time,TIME_DATE|TIME_SECONDS),
            DoubleToString(g_scanner_rows[row].execution_price,
               (int)SymbolInfoInteger(g_scanner_rows[row].symbol,SYMBOL_DIGITS)),
            DoubleToString(g_scanner_rows[row].execution_stop,
               (int)SymbolInfoInteger(g_scanner_rows[row].symbol,SYMBOL_DIGITS)),
            DoubleToString(g_scanner_rows[row].execution_target1,
               (int)SymbolInfoInteger(g_scanner_rows[row].symbol,SYMBOL_DIGITS)),
            DoubleToString(g_scanner_rows[row].execution_target2,
               (int)SymbolInfoInteger(g_scanner_rows[row].symbol,SYMBOL_DIGITS)),
            DoubleToString(g_scanner_rows[row].execution_target,
               (int)SymbolInfoInteger(g_scanner_rows[row].symbol,SYMBOL_DIGITS)),
            DoubleToString(g_scanner_rows[row].execution_volume,8),
            g_scanner_rows[row].execution_order,g_scanner_rows[row].execution_deal);
      ObjectSetString(0,g_prefix+"SCAN_STATUS_"+suffix,OBJPROP_TOOLTIP,tooltip);
     }
   for(int display=shown;display<32;display++)
     {
      string suffix=IntegerToString(display);
      string names[7]={g_prefix+"SCAN_SYMBOL_"+suffix,g_prefix+"SCAN_H1_"+suffix,
                       g_prefix+"SCAN_STRATEGY_"+suffix,g_prefix+"SCAN_M15_"+suffix,
                       g_prefix+"SCAN_SIGNAL_"+suffix,g_prefix+"SCAN_STATUS_"+suffix,
                       g_prefix+"SCAN_SCORE_"+suffix};
      for(int j=0;j<ArraySize(names);j++) ObjectDelete(0,names[j]);
     }
   int diagnostic_y=190+shown*18;
   SetDashboardLabel(g_prefix+"SCAN_WHY",
      "WHY IS THE EA NOT TRADING? "+g_last_reason,10,diagnostic_y,clrDarkSlateGray,110);
  }

void UpdateDashboard()
  {
   if(!InpShowDashboard && !InpShowScannerDashboard)
     {
      Comment("");
      return;
     }
   BellySignal m15,h1;
   BellyZone m15_zones[],h1_zones[];
   MqlRates m15_rates[],h1_rates[];
   ENUM_BELLY_DIRECTION md=BELLY_NONE,hd=BELLY_NONE;
   string supply="None",demand="None";
   double realized=0.0,floating=0.0;
   if(InpShowDashboard && GetSignal(_Symbol,InpEntryTimeframe,m15,m15_zones,m15_rates))
     {
      md=m15.direction;
      SetZoneDescriptions(_Symbol,m15_zones,supply,demand);
     }
   if(InpShowDashboard && GetSignal(_Symbol,InpConfirmationTimeframe,h1,h1_zones,h1_rates))
      hd=h1.direction;
   if(InpShowDashboard)
     {
      if(!TodayStats(realized,floating))
         g_last_reason="Warning: unable to read today's trade history";
      DrawDashboard(hd,md,supply,demand,realized,floating);
     }
   if(InpShowScannerDashboard) DrawScannerDashboard();
   if(InpShowTradeInfoPanel) DrawTradeInfoPanel();
  }

int OnInit()
  {
   if(InpEntryTimeframe!=PERIOD_M1)
     {
      Print("This signal-level configuration requires M1 entry timeframe.");
      return INIT_PARAMETERS_INCORRECT;
     }
   if(InpRiskPercent<=0.0 || InpMaximumOpenTrades<1 || InpMaximumTradesPerSymbol<1 ||
      InpMaximumPositionsPerStrategy<1 || InpMaximumScalpTrades<0 ||
      InpMaximumHoldingTrades<0 ||
      InpMinimumRiskReward<=0.0 || InpPivotLeftRight<1 || InpZoneLookbackBars<40 ||
      InpMaximumDailyLossPercent<=0.0 || InpMaximumDailyDrawdownPercent<=0.0 ||
      InpMaximumSpreadPoints<=0.0 || InpDojiBodyPercent<=0.0 || InpDojiBodyPercent>100.0 ||
      InpZoneMaxWidthATR<=0.0 || InpDisplacementATR<=0.0 || InpTrailingATRMultiplier<=0.0 ||
      InpZoneMaxAgeBars<1 || InpDisplacementBars<1 || InpMaximumZonesPerSide<1 ||
      (InpUseFixedLot && InpFixedLot<=0.0) || InpBreakEvenAtR<=0.0 ||
      InpSessionStartHour<0 || InpSessionStartHour>23 ||
      InpSessionEndHour<0 || InpSessionEndHour>23 ||
      InpSymbolsPerTimer<1 || InpDashboardMaximumRows<1 || InpDashboardMaximumRows>30 ||
      InpMaximumDailyTrades<1 || InpMaximumAccountRiskPercent<=0.0 ||
      InpMaximumCorrelatedRiskPercent<=0.0 || InpMaximumCorrelatedPositions<1 ||
      InpTimerSeconds<1 || InpRiskPercent<=0.0 || InpBellyRiskPercent<=0.0 ||
      InpSpikeRiskPercent<=0.0 || InpAntiSpikeRiskPercent<=0.0 ||
      InpMaximumAccountRiskPercent>100.0 || InpMaximumCorrelatedRiskPercent>100.0 ||
      InpPendingSignalExpiryBars<1 ||
      InpMinimumCandlesBetweenSignals<5 ||
      InpPredictiveSpikeArrowScore<90 || InpPredictiveSpikeArrowScore>100 ||
      InpMinimumTrendADX<=0.0 || InpTrendMinimumSeparationATR<=0.0 ||
      InpTrendArrowCooldownCandles<1 ||
      InpMaximumStructureLevels<1 || InpStructureLookbackBars<40 ||
      InpMaximumReactionZones<0 || InpEqualLevelToleranceATR<=0.0 ||
      InpSpikeWatchScore<1 || InpSpikeWatchScore>=InpSpikeDevelopingScore ||
      InpSpikeDevelopingScore>=InpSpikeConfirmedScore ||
      InpSpikeConfirmedScore>=InpSpikeVeryStrongScore || InpSpikeVeryStrongScore>100 ||
      InpEarlySpikeWarningATR<=0.0 ||
      InpDevelopingSpikeWarningATR<=InpEarlySpikeWarningATR ||
      InpStrongSpikeWarningATR<=InpDevelopingSpikeWarningATR ||
      InpTP1RiskReward<=0.0 || InpTP2RiskReward<=InpTP1RiskReward ||
      InpTP3RiskReward<=InpTP2RiskReward ||
      InpTP1AllocationPercent<0.0 || InpTP2AllocationPercent<0.0 ||
      InpTP3AllocationPercent<0.0 ||
      MathAbs(InpTP1AllocationPercent+InpTP2AllocationPercent+
              InpTP3AllocationPercent-100.0)>0.01 ||
      InpScalpTargetMultiplier<=0.0 || InpHoldTargetMultiplier<=0.0 ||
      InpScalpStrengthMaximum<0 || InpHoldStrengthMinimum<=InpScalpStrengthMaximum ||
      InpSpikeRangeATR<=0.0 || InpSpikeHistoryRangeMultiplier<=0.0 ||
      InpSpikeBodyRangePercent<=0.0 || InpSpikeBodyRangePercent>100.0 ||
      InpSpikeWickRangePercent<=0.0 || InpSpikeWickRangePercent>100.0 ||
      InpAntiSpikeWickRatio<=0.0)
      return INIT_PARAMETERS_INCORRECT;
   if(InpRunBasicSanityChecksOnInit && !RunBasicSanityChecks())
     {
      Print("Internal candle primitive sanity check failed.");
      return INIT_FAILED;
     }
   g_trade.SetExpertMagicNumber(InpMagicNumber);
   g_trade.SetDeviationInPoints(InpDeviationPoints);
   g_trade.SetAsyncMode(false);
   if(!ApplyCleanChart(ChartID(),_Symbol))
      return INIT_FAILED;
   RestoreAllOpenChartsHistory();
   RestoreExecutionHistoryMarkers(_Symbol);
   RestoreSpikePredictionMarkers(_Symbol);
   RestoreLatestExecutionHistory();
   g_confirmed_entry_count=CountConfirmedHistoryEntries();
   BellySignal initial_signal;
   BellyZone initial_zones[];
   MqlRates initial_rates[];
   if(GetSignal(_Symbol,InpEntryTimeframe,initial_signal,initial_zones,initial_rates))
     {
      if(initial_signal.pattern!=PATTERN_NONE)
        {
         string initial_description=PatternName(initial_signal.pattern)+" @ "+
                                    TimeToString(initial_signal.bar_time,TIME_DATE|TIME_MINUTES);
         if(initial_signal.direction==BELLY_BUY) g_last_buy=initial_description;
         else g_last_sell=initial_description;
         g_last_signal_strength=initial_signal.strength;
        }
     }
   EventSetTimer(MathMax(1,InpTimerSeconds));
   Print("Sniper Guru FX initialized. Visual-only=",InpVisualOnly,
         " auto-trading=",InpAutoTrading,
         " market discovery=",InpAutomaticMarketDiscovery,
         " multi-symbol=",InpEnableMultiSymbolScanning,
         ". Strategy rules are an explicit approximation; no profitability is implied.");
   return INIT_SUCCEEDED;
  }

void OnDeinit(const int reason)
  {
   EventKillTimer();
   Comment("");
   for(int i=ObjectsTotal(0)-1;i>=0;i--)
     {
      string name=ObjectName(0,i);
      if(StringFind(name,g_prefix+"SCAN_")==0 ||
         StringFind(name,g_prefix+"TRADE_PANEL_")==0 ||
         name==g_prefix+"ENTRY" || name==g_prefix+"STOP" ||
         name==g_prefix+"TARGET" || name==g_prefix+"BE")
         ObjectDelete(0,name);
     }
  }

void OnTick()
  {
   ManagePositions();
   CheckDevelopingSpike(_Symbol,PERIOD_M1);
   if(InpEntryTimeframe!=PERIOD_M1)
      CheckDevelopingSpike(_Symbol,InpEntryTimeframe);
   TradeCandidate candidates[];
   ArrayResize(candidates,ArraySize(g_pending_candidates));
   for(int i=0;i<ArraySize(g_pending_candidates);i++)
      CopyCandidate(candidates[i],g_pending_candidates[i]);
   ScanSymbol(_Symbol,candidates);
   ExecuteCandidates(candidates);
  }

void OnTimer()
  {
   ManagePositions();
   ScanMarkets();
   ApplyCleanChart(ChartID(),_Symbol);
  }

void OnTradeTransaction(const MqlTradeTransaction &trans,const MqlTradeRequest &request,
                        const MqlTradeResult &result)
  {
   if(trans.type!=TRADE_TRANSACTION_DEAL_ADD || trans.deal==0) return;
   if(!HistoryDealSelect(trans.deal)) return;
   if((ulong)HistoryDealGetInteger(trans.deal,DEAL_MAGIC)!=InpMagicNumber) return;
   ENUM_DEAL_ENTRY entry=(ENUM_DEAL_ENTRY)HistoryDealGetInteger(trans.deal,DEAL_ENTRY);
   string symbol=HistoryDealGetString(trans.deal,DEAL_SYMBOL);
   ulong position_id=(ulong)HistoryDealGetInteger(trans.deal,DEAL_POSITION_ID);
   if(entry==DEAL_ENTRY_IN || entry==DEAL_ENTRY_INOUT)
     {
      DrawExecutionHistoryMarker(trans.deal);
      if(g_latest_execution.valid && g_latest_execution.symbol==symbol &&
         (g_latest_execution.position_id==0 || g_latest_execution.position_id==position_id))
        {
         g_latest_execution.position_id=position_id;
         g_latest_execution.deal=trans.deal;
         g_latest_execution.entry=HistoryDealGetDouble(trans.deal,DEAL_PRICE);
         g_latest_execution.volume=HistoryDealGetDouble(trans.deal,DEAL_VOLUME);
         g_latest_execution.time=(datetime)HistoryDealGetInteger(trans.deal,DEAL_TIME);
         g_latest_execution.position_open=true;
         for(int i=PositionsTotal()-1;i>=0;i--)
           {
            ulong ticket=PositionGetTicket(i);
            if(ticket==0 || (ulong)PositionGetInteger(POSITION_IDENTIFIER)!=position_id) continue;
            g_latest_execution.position_ticket=ticket;
            g_latest_execution.entry=PositionGetDouble(POSITION_PRICE_OPEN);
            g_latest_execution.stop=PositionGetDouble(POSITION_SL);
            g_latest_execution.target=PositionGetDouble(POSITION_TP);
            g_latest_execution.volume=PositionGetDouble(POSITION_VOLUME);
            break;
           }
        }
      return;
     }
   if(entry!=DEAL_ENTRY_OUT && entry!=DEAL_ENTRY_OUT_BY) return;
   bool position_still_open=false;
   ulong remaining_ticket=0;
   for(int i=PositionsTotal()-1;i>=0;i--)
     {
      ulong ticket=PositionGetTicket(i);
      if(ticket==0 || (ulong)PositionGetInteger(POSITION_IDENTIFIER)!=position_id ||
         (ulong)PositionGetInteger(POSITION_MAGIC)!=InpMagicNumber) continue;
      position_still_open=true;
      remaining_ticket=ticket;
      break;
     }
   if(g_latest_execution.valid && g_latest_execution.position_id==position_id)
     {
      g_latest_execution.position_open=position_still_open;
      if(position_still_open && PositionSelectByTicket(remaining_ticket))
        {
         g_latest_execution.position_ticket=remaining_ticket;
         g_latest_execution.volume=PositionGetDouble(POSITION_VOLUME);
         g_latest_execution.floating=PositionGetDouble(POSITION_PROFIT)+
                                     PositionGetDouble(POSITION_SWAP);
        }
     }
   ENUM_DEAL_REASON exit_reason=(ENUM_DEAL_REASON)HistoryDealGetInteger(trans.deal,DEAL_REASON);
   string exit_event=position_still_open?"POSITION PARTIALLY CLOSED":
      (exit_reason==DEAL_REASON_TP?"TP3 REACHED":
       (exit_reason==DEAL_REASON_SL?"STOP LOSS HIT":
        (exit_reason==DEAL_REASON_EXPERT?"POSITION CLOSED BY STRATEGY":
         "POSITION CLOSED")));
   double exit_price=HistoryDealGetDouble(trans.deal,DEAL_PRICE);
   int digits=(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS);
   SendTradeEventNotification(StringFormat("%I64u_EXIT_%I64u",position_id,trans.deal),
      "SNIPER GURU FX - "+exit_event,
      StringFormat("Symbol: %s\nPosition: %I64u\nExit price: %s\nTime: %s",
         symbol,position_id,DoubleToString(exit_price,digits),
         TimeToString((datetime)HistoryDealGetInteger(trans.deal,DEAL_TIME),
                      TIME_DATE|TIME_SECONDS)));
   long chart=FindOrOpenSymbolChart(symbol);
   if(chart==0) return;
   datetime when=(datetime)HistoryDealGetInteger(trans.deal,DEAL_TIME);
   double price=HistoryDealGetDouble(trans.deal,DEAL_PRICE);
   ENUM_DEAL_TYPE deal_type=(ENUM_DEAL_TYPE)HistoryDealGetInteger(trans.deal,DEAL_TYPE);
   string name=g_prefix+"EXIT_"+IntegerToString((long)trans.deal);
   if(ObjectFind(chart,name)>=0) return;
   ObjectCreate(chart,name,OBJ_ARROW,0,when,price);
   ObjectSetInteger(chart,name,OBJPROP_ARROWCODE,deal_type==DEAL_TYPE_SELL?234:233);
   ObjectSetInteger(chart,name,OBJPROP_COLOR,clrGold);
   ObjectSetInteger(chart,name,OBJPROP_WIDTH,2);
   ObjectSetString(chart,name,OBJPROP_TOOLTIP,StringFormat("%s position exit @ %s",
                    symbol,DoubleToString(price,(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS))));
   ChartRedraw(chart);
   g_last_reason=StringFormat("%s position closed at %s; deal %I64u",symbol,
                              DoubleToString(price,(int)SymbolInfoInteger(symbol,SYMBOL_DIGITS)),
                              trans.deal);
   Print(g_last_reason);
  }

void OnChartEvent(const int id,const long &lparam,const double &dparam,const string &sparam)
  {
   if(id==CHARTEVENT_CHART_CHANGE)
     {
      ApplyCleanChart(ChartID(),_Symbol);
      RestoreExecutionHistoryMarkers(_Symbol);
      RestoreSpikePredictionMarkers(_Symbol);
      return;
     }
   if(id!=CHARTEVENT_OBJECT_CLICK) return;
   string prefix=g_prefix+"SCAN_SYMBOL_";
   if(StringFind(sparam,prefix)!=0) return;
   int display=(int)StringToInteger(StringSubstr(sparam,StringLen(prefix)));
   if(display<0 || display>=ArraySize(g_dashboard_symbol_rows)) return;
   int row=g_dashboard_symbol_rows[display];
   if(row<0 || row>=ArraySize(g_scanner_rows)) return;
   ResetLastError();
   long chart=ChartOpen(g_scanner_rows[row].symbol,InpEntryTimeframe);
   if(chart==0)
      Print("Unable to open chart for ",g_scanner_rows[row].symbol,
            ": error ",GetLastError());
   else
      RestoreExecutionHistoryMarkers(g_scanner_rows[row].symbol);
  }
