import React, { useState, useMemo, useRef } from 'react';
import { 
  BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer, 
  LineChart, Line, Cell, PieChart, Pie, ScatterChart, Scatter, ReferenceLine, AreaChart, Area
} from 'recharts';
import { 
  LayoutDashboard, TrendingUp, Filter, AlertCircle, CheckCircle, 
  FileText, Store, Briefcase, ChevronRight, Activity, AlertTriangle, 
  TrendingDown, HelpCircle, Upload, Plus, Save, Table, ChevronDown, ChevronUp
} from 'lucide-react';

// --- INITIAL DATASET (Fallback - 35 Records) ---
const initialData = [
  {"week": 1, "month": "25-Nov", "store_code": "U094", "store_name": "PPWK", "am": "Sirimon Supaphet", "dm": "Pranom Phosri", "score_cash": 71.43, "score_inventory": 58.54, "score_pricelabel": 95.45, "score_merchandise": 81.4, "score_facility": 100.0, "score_doctask": 61.54, "score_safety": 67.74, "score_final": 75.92, "grade": "B", "failed_items": ["Cash-4. Bill payment", "Inventory-1. Stock accuracy", "Merchandise-- The walkway not blocked", "Document and Task-In-store logbooks must follow guidelines", "Safety-Safety signage display correctly", "Safety-Ensure top boxes are stable"]},
  {"week": 1, "month": "25-Nov", "store_code": "U005", "store_name": "PSTK", "am": "Sirimon Supaphet", "dm": "Pranom Phosri", "score_cash": 71.43, "score_inventory": 78.05, "score_pricelabel": 72.73, "score_merchandise": 86.05, "score_facility": 82.14, "score_doctask": 51.92, "score_safety": 67.74, "score_final": 73.88, "grade": "B", "failed_items": ["Cash-3. Daily sales", "price label-5. No Price label", "Facility-6. CCTV", "Document and Task-In-store logbooks must be fully recorded", "Safety-Safety signage display correctly"]},
  {"week": 1, "month": "25-Nov", "store_code": "U065", "store_name": "PBHK", "am": "Sirimon Supaphet", "dm": "Pranom Phosri", "score_cash": 64.29, "score_inventory": 87.8, "score_pricelabel": 95.45, "score_merchandise": 93.02, "score_facility": 100.0, "score_doctask": 48.08, "score_safety": 83.87, "score_final": 81.22, "grade": "B", "failed_items": ["Cash-1. Petty cash", "Inventory-1. Stock accuracy", "Safety-Ensure top boxes are stable"]},
  {"week": 1, "month": "25-Nov", "store_code": "U016", "store_name": "PLTK", "am": "Sirimon Supaphet", "dm": "Chanapat Pason", "score_cash": 35.71, "score_inventory": 65.85, "score_pricelabel": 59.09, "score_merchandise": 48.84, "score_facility": 75.0, "score_doctask": 51.92, "score_safety": 51.61, "score_final": 57.14, "grade": "D", "failed_items": ["Cash-2. Cashier cash", "Cash-3. Daily sales", "Inventory-1. Stock accuracy", "price label-5. No Price label", "Merchandise-- Messy and unattractive display", "Facility-6. CCTV", "Safety-Safety box key"]},
  {"week": 1, "month": "25-Nov", "store_code": "U099", "store_name": "PCZK", "am": "Sirimon Supaphet", "dm": "Pranom Phosri", "score_cash": 82.14, "score_inventory": 95.12, "score_pricelabel": 81.82, "score_merchandise": 100.0, "score_facility": 100.0, "score_doctask": 73.08, "score_safety": 67.74, "score_final": 87.76, "grade": "A", "failed_items": ["Cash-4. Bill payment", "Safety-Safety signage display correctly"]},
  {"week": 1, "month": "25-Nov", "store_code": "BS65", "store_name": "PPYK", "am": "(Vacant)", "dm": "Palacha Nunkeaw", "score_cash": 82.14, "score_inventory": 68.42, "score_pricelabel": 45.45, "score_merchandise": 97.67, "score_facility": 96.43, "score_doctask": 59.62, "score_safety": 67.74, "score_final": 76.45, "grade": "B", "failed_items": ["Cash-2. Cashier cash", "price label-5. No Price label", "Facility-1. Lighting", "Safety-Safety signage display correctly"]},
  {"week": 1, "month": "25-Nov", "store_code": "BS57", "store_name": "PSLT", "am": "(Vacant)", "dm": "Palacha Nunkeaw", "score_cash": 46.43, "score_inventory": 51.22, "score_pricelabel": 95.45, "score_merchandise": 69.77, "score_facility": 85.71, "score_doctask": 50.0, "score_safety": 67.74, "score_final": 65.71, "grade": "C", "failed_items": ["Cash-2. Cashier cash", "Inventory-1. Stock accuracy", "Merchandise-- Messy and unattractive display", "Safety-Safety signage display correctly"]},
  {"week": 1, "month": "25-Nov", "store_code": "BS32", "store_name": "PSWS", "am": "(Vacant)", "dm": "Palacha Nunkeaw", "score_cash": 71.43, "score_inventory": 84.21, "score_pricelabel": 95.45, "score_merchandise": 83.72, "score_facility": 89.29, "score_doctask": 63.46, "score_safety": 83.87, "score_final": 79.75, "grade": "B", "failed_items": ["Cash-3. Daily sales", "Merchandise-- Product fallen from shelf", "Safety-Safety signage display correctly"]},
  {"week": 1, "month": "25-Nov", "store_code": "BS47", "store_name": "PANB", "am": "(Vacant)", "dm": "Palacha Nunkeaw", "score_cash": 35.71, "score_inventory": 56.1, "score_pricelabel": 22.73, "score_merchandise": 34.88, "score_facility": 82.14, "score_doctask": 66.67, "score_safety": 35.48, "score_final": 48.57, "grade": "D", "failed_items": ["Cash-1. Petty cash", "price label-5. No Price label", "Merchandise-- Messy and unattractive display", "Safety-Fire extinguishers"]},
  {"week": 1, "month": "25-Nov", "store_code": "BS48", "store_name": "PKPB", "am": "(Vacant)", "dm": "Palacha Nunkeaw", "score_cash": 100.0, "score_inventory": 43.9, "score_pricelabel": 100.0, "score_merchandise": 74.42, "score_facility": 78.57, "score_doctask": 84.62, "score_safety": 67.74, "score_final": 76.33, "grade": "B", "failed_items": ["Inventory-1. Stock accuracy", "Facility-6. CCTV", "Safety-Fire extinguishers"]},
  {"week": 1, "month": "25-Nov", "store_code": "C007", "store_name": "BCKP", "am": "Pinpaka Jantawong", "dm": "Arnon Krasobthong", "score_cash": 82.14, "score_inventory": 87.8, "score_pricelabel": 100.0, "score_merchandise": 93.02, "score_facility": 100.0, "score_doctask": 88.46, "score_safety": 83.87, "score_final": 90.2, "grade": "S", "failed_items": ["Cash-4. Bill payment", "Safety-Ensure top boxes are stable"]},
  {"week": 1, "month": "25-Nov", "store_code": "BN51", "store_name": "LMES", "am": "Cyrus Lim Wen Hong", "dm": "Phuwadon Phengbanrai", "score_cash": 46.43, "score_inventory": 72.73, "score_pricelabel": 36.36, "score_merchandise": 51.16, "score_facility": 100.0, "score_doctask": 57.69, "score_safety": 67.74, "score_final": 61.6, "grade": "C", "failed_items": ["Cash-1. Petty cash", "Inventory-1. Stock accuracy", "price label-5. No Price label", "Merchandise-- Messy and unattractive display", "Safety-Safety signage display correctly"]},
  {"week": 1, "month": "25-Nov", "store_code": "BN21", "store_name": "PLFO", "am": "Cyrus Lim Wen Hong", "dm": "Phuwadon Phengbanrai", "score_cash": 53.57, "score_inventory": 57.58, "score_pricelabel": 22.73, "score_merchandise": 34.88, "score_facility": 100.0, "score_doctask": 46.15, "score_safety": 35.48, "score_final": 50.0, "grade": "D", "failed_items": ["Cash-3. Daily sales", "Inventory-1. Stock accuracy", "price label-5. No Price label", "Merchandise-- Messy and unattractive display", "Safety-Fire extinguishers"]},
  {"week": 1, "month": "25-Nov", "store_code": "BN29", "store_name": "PMKM", "am": "Cyrus Lim Wen Hong", "dm": "Phuwadon Phengbanrai", "score_cash": 64.29, "score_inventory": 85.37, "score_pricelabel": 100.0, "score_merchandise": 76.74, "score_facility": 100.0, "score_doctask": 78.85, "score_safety": 51.61, "score_final": 79.75, "grade": "B", "failed_items": ["Cash-3. Daily sales", "Safety-Correctness of fire escaping map"]},
  {"week": 1, "month": "25-Nov", "store_code": "BW76", "store_name": "LTAK", "am": "Cyrus Lim Wen Hong", "dm": "Phuwadon Phengbanrai", "score_cash": 82.14, "score_inventory": 73.17, "score_pricelabel": 59.09, "score_merchandise": 67.44, "score_facility": 100.0, "score_doctask": 63.46, "score_safety": 51.61, "score_final": 70.2, "grade": "B", "failed_items": ["Cash-1. Petty cash", "price label-5. No Price label", "Safety-Correctness of fire escaping map"]},
  {"week": 2, "month": "25-Nov", "store_code": "BB63", "store_name": "RMPL", "am": "Jaruporn Saefung", "dm": "I-lada Photang", "score_cash": 80.0, "score_inventory": 68.29, "score_pricelabel": 100.0, "score_merchandise": 100.0, "score_facility": 81.48, "score_doctask": 69.23, "score_safety": 67.74, "score_final": 81.97, "grade": "B", "failed_items": ["Cash-4. Bill payment", "Inventory-1. Stock accuracy", "Facility-6. CCTV", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "B116", "store_name": "MYMB", "am": "Jaruporn Saefung", "dm": "Kamonwan Moralai", "score_cash": 60.0, "score_inventory": 46.34, "score_pricelabel": 45.45, "score_merchandise": 62.79, "score_facility": 82.14, "score_doctask": 57.69, "score_safety": 67.74, "score_final": 59.18, "grade": "D", "failed_items": ["Cash-1. Petty cash", "Inventory-6. Product expiry date", "price label-5. No Price label", "Facility-6. CCTV", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "B111", "store_name": "PKHB", "am": "Jaruporn Saefung", "dm": "Kamonwan Moralai", "score_cash": 60.0, "score_inventory": 63.16, "score_pricelabel": 52.63, "score_merchandise": 74.42, "score_facility": 96.3, "score_doctask": 61.54, "score_safety": 51.61, "score_final": 66.11, "grade": "C", "failed_items": ["Cash-2. Cashier cash", "Inventory-1. Stock accuracy", "price label-5. No Price label", "Safety-Fire extinguishers"]},
  {"week": 2, "month": "25-Nov", "store_code": "B101", "store_name": "PPNK", "am": "Jaruporn Saefung", "dm": "Saknarong Yingmeema", "score_cash": 40.0, "score_inventory": 75.61, "score_pricelabel": 59.09, "score_merchandise": 86.05, "score_facility": 81.48, "score_doctask": 61.54, "score_safety": 51.61, "score_final": 67.76, "grade": "C", "failed_items": ["Cash-1. Petty cash", "price label-5. No Price label", "Facility-6. CCTV", "Safety-Fire extinguishers"]},
  {"week": 2, "month": "25-Nov", "store_code": "B023", "store_name": "PYSR", "am": "Jaruporn Saefung", "dm": "I-lada Photang", "score_cash": 40.0, "score_inventory": 92.11, "score_pricelabel": 52.63, "score_merchandise": 100.0, "score_facility": 82.14, "score_doctask": 46.15, "score_safety": 33.33, "score_final": 67.23, "grade": "C", "failed_items": ["Cash-2. Cashier cash", "price label-5. No Price label", "Facility-6. CCTV", "Safety-Correctness of fire escaping map"]},
  {"week": 2, "month": "25-Nov", "store_code": "BW08", "store_name": "LKPS", "am": "Montira Udom", "dm": "Tonboon Boonkliang", "score_cash": 80.0, "score_inventory": 73.17, "score_pricelabel": 77.27, "score_merchandise": 90.7, "score_facility": 77.78, "score_doctask": 59.62, "score_safety": 67.74, "score_final": 75.41, "grade": "B", "failed_items": ["Cash-1. Petty cash", "Inventory-1. Stock accuracy", "price label-5. No Price label", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "BW40", "store_name": "PDNT", "am": "Montira Udom", "dm": "Namfon Keawket", "score_cash": 40.0, "score_inventory": 58.54, "score_pricelabel": 77.27, "score_merchandise": 79.07, "score_facility": 82.14, "score_doctask": 63.46, "score_safety": 83.87, "score_final": 70.2, "grade": "B", "failed_items": ["Cash-1. Petty cash", "Inventory-1. Stock accuracy", "price label-5. No Price label", "Facility-6. CCTV", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "BW59", "store_name": "PBPK", "am": "Montira Udom", "dm": "Namfon Keawket", "score_cash": 50.0, "score_inventory": 75.0, "score_pricelabel": 0.0, "score_merchandise": 72.09, "score_facility": 86.96, "score_doctask": 29.41, "score_safety": 57.69, "score_final": 62.11, "grade": "C", "failed_items": ["Cash-1. Petty cash", "Inventory-1. Stock accuracy", "price label-2. The price tag matches the product.", "Facility-6. CCTV", "Safety-Safety box key"]},
  {"week": 2, "month": "25-Nov", "store_code": "BW79", "store_name": "PMKK", "am": "Montira Udom", "dm": "Namfon Keawket", "score_cash": 60.0, "score_inventory": 73.08, "score_pricelabel": 22.73, "score_merchandise": 60.47, "score_facility": 95.65, "score_doctask": 48.08, "score_safety": 83.87, "score_final": 58.37, "grade": "D", "failed_items": ["Cash-1. Petty cash", "Inventory-3. Efficiency on stock", "price label-5. No Price label", "Safety-Ensure top boxes are stable"]},
  {"week": 2, "month": "25-Nov", "store_code": "BW49", "store_name": "PBBL", "am": "Montira Udom", "dm": "Tonboon Boonkliang", "score_cash": 80.0, "score_inventory": 100.0, "score_pricelabel": 100.0, "score_merchandise": 97.67, "score_facility": 96.43, "score_doctask": 63.46, "score_safety": 83.87, "score_final": 86.94, "grade": "A", "failed_items": ["Cash-2. Cashier cash", "Facility-2. Air conditioner", "Safety-Ensure top boxes are stable"]},
  {"week": 2, "month": "25-Nov", "store_code": "BB38", "store_name": "LRMT", "am": "Jaruporn Saefung", "dm": "Saknarong Yingmeema", "score_cash": 100.0, "score_inventory": 65.85, "score_pricelabel": 72.73, "score_merchandise": 83.72, "score_facility": 100.0, "score_doctask": 53.85, "score_safety": 83.87, "score_final": 77.96, "grade": "B", "failed_items": ["Inventory-1. Stock accuracy", "Merchandise-- Product fallen from shelf", "Safety-Ensure top boxes are stable"]},
  {"week": 2, "month": "25-Nov", "store_code": "B120", "store_name": "MPMB", "am": "Jaruporn Saefung", "dm": "Saknarong Yingmeema", "score_cash": 100.0, "score_inventory": 58.54, "score_pricelabel": 59.09, "score_merchandise": 90.7, "score_facility": 100.0, "score_doctask": 59.62, "score_safety": 67.74, "score_final": 77.14, "grade": "B", "failed_items": ["Inventory-1. Stock accuracy", "price label-5. No Price label", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "B065", "store_name": "PPHN", "am": "Jaruporn Saefung", "dm": "Kamonwan Moralai", "score_cash": 100.0, "score_inventory": 53.66, "score_pricelabel": 40.91, "score_merchandise": 81.4, "score_facility": 100.0, "score_doctask": 61.54, "score_safety": 67.74, "score_final": 71.43, "grade": "B", "failed_items": ["Inventory-1. Stock accuracy", "price label-5. No Price label", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "B064", "store_name": "PTNP", "am": "Jaruporn Saefung", "dm": "Kamonwan Moralai", "score_cash": 80.0, "score_inventory": 73.17, "score_pricelabel": 40.91, "score_merchandise": 76.74, "score_facility": 100.0, "score_doctask": 65.38, "score_safety": 70.0, "score_final": 72.65, "grade": "B", "failed_items": ["Cash-4. Bill payment", "price label-5. No Price label", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "BB54", "store_name": "KSPR", "am": "Jaruporn Saefung", "dm": "I-lada Photang", "score_cash": 60.0, "score_inventory": 91.67, "score_pricelabel": 100.0, "score_merchandise": 90.7, "score_facility": 96.43, "score_doctask": 75.0, "score_safety": 67.74, "score_final": 85.0, "grade": "A", "failed_items": ["Cash-3. Daily sales", "Inventory-1. Stock accuracy", "Facility-1. Lighting", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "B087", "store_name": "PTTL", "am": "Sudarat Kheawsod", "dm": "Wanida Tapsinthopsakul", "score_cash": 60.0, "score_inventory": 84.21, "score_pricelabel": 81.82, "score_merchandise": 83.72, "score_facility": 78.57, "score_doctask": 65.38, "score_safety": 51.61, "score_final": 73.88, "grade": "B", "failed_items": ["Cash-1. Petty cash", "price label-5. No Price label", "Safety-Safety box key"]},
  {"week": 2, "month": "25-Nov", "store_code": "B106", "store_name": "PTMB", "am": "Sudarat Kheawsod", "dm": "Wanida Tapsinthopsakul", "score_cash": 60.0, "score_inventory": 39.02, "score_pricelabel": 59.09, "score_merchandise": 41.86, "score_facility": 78.57, "score_doctask": 51.92, "score_safety": 64.52, "score_final": 56.73, "grade": "D", "failed_items": ["Cash-4. Bill payment", "Inventory-1. Stock accuracy", "price label-5. No Price label", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "B048", "store_name": "MTTR", "am": "Sudarat Kheawsod", "dm": "Wanida Tapsinthopsakul", "score_cash": 80.0, "score_inventory": 75.61, "score_pricelabel": 63.64, "score_merchandise": 65.12, "score_facility": 96.3, "score_doctask": 59.62, "score_safety": 67.74, "score_final": 72.13, "grade": "B", "failed_items": ["Cash-4. Bill payment", "price label-5. No Price label", "Safety-Safety signage display correctly"]},
  {"week": 2, "month": "25-Nov", "store_code": "BB67", "store_name": "PRWD", "am": "Sudarat Kheawsod", "dm": "Sunisa Surakraikul", "score_cash": 40.0, "score_inventory": 70.73, "score_pricelabel": 59.09, "score_merchandise": 65.12, "score_facility": 81.48, "score_doctask": 38.46, "score_safety": 16.13, "score_final": 54.1, "grade": "D", "failed_items": ["Cash-2. Cashier cash", "price label-5. No Price label", "Facility-2. Air conditioner", "Safety-Safety box key"]},
  {"week": 2, "month": "25-Nov", "store_code": "B055", "store_name": "PBKL", "am": "Sudarat Kheawsod", "dm": "Sunisa Surakraikul", "score_cash": 80.0, "score_inventory": 78.05, "score_pricelabel": 63.64, "score_merchandise": 65.12, "score_facility": 96.43, "score_doctask": 53.85, "score_safety": 51.61, "score_final": 69.39, "grade": "C", "failed_items": ["Cash-2. Cashier cash", "price label-5. No Price label", "Facility-1. Lighting", "Safety-Safety signage display correctly"]}
];

// --- HELPER COMPONENTS ---

const StatCard = ({ title, value, subtext, icon: Icon, colorClass }) => (
  <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-200 hover:shadow-md transition-shadow">
    <div className="flex items-center justify-between">
      <div>
        <p className="text-sm font-medium text-gray-500 uppercase tracking-wider">{title}</p>
        <h3 className="text-2xl font-bold mt-1 text-gray-900">{value}</h3>
      </div>
      <div className={`p-3 rounded-full ${colorClass} bg-opacity-10`}>
        <Icon className={`w-6 h-6 ${colorClass.replace('bg-', 'text-')}`} />
      </div>
    </div>
    {subtext && <p className="text-xs text-gray-500 mt-2">{subtext}</p>}
  </div>
);

const ScoreCard = ({ title, value, subtext, subColor = "text-gray-500", highlightValue = false }) => (
  <div className="bg-white p-5 rounded-lg border border-gray-200 shadow-sm flex flex-col justify-between h-full">
    <p className="text-sm font-medium text-gray-500 uppercase tracking-wide">{title}</p>
    <div className="mt-2">
      <h3 className={`text-3xl font-bold ${highlightValue ? 'text-red-600' : 'text-gray-900'}`}>{value}</h3>
      <p className={`text-xs mt-1 font-medium ${subColor}`}>{subtext}</p>
    </div>
  </div>
);

const Sparkline = ({ data }) => (
  <div className="h-8 w-24">
    <ResponsiveContainer width="100%" height="100%">
      <AreaChart data={data}>
        <Area 
          type="monotone" 
          dataKey="score" 
          stroke={data[data.length-1]?.score >= data[0]?.score ? "#22c55e" : "#ef4444"} 
          fill={data[data.length-1]?.score >= data[0]?.score ? "#dcfce7" : "#fee2e2"} 
          strokeWidth={2}
        />
      </AreaChart>
    </ResponsiveContainer>
  </div>
);

const getGradeColor = (grade) => {
  switch (grade) {
    case 'S': return 'bg-green-100 text-green-900 border-green-300 ring-2 ring-green-500/20';
    case 'A': return 'bg-green-100 text-green-900 border-green-300 ring-2 ring-green-500/20';
    case 'B': return 'bg-yellow-100 text-yellow-900 border-yellow-300 ring-2 ring-yellow-500/20';
    case 'C': return 'bg-orange-100 text-orange-900 border-orange-300 ring-2 ring-orange-500/20';
    default: return 'bg-red-100 text-red-900 border-red-300 ring-2 ring-red-500/20';
  }
};

const getScoreColor = (score) => {
  if (isNaN(score)) return 'text-gray-400';
  if (score >= 80) return 'text-green-700 font-bold';
  if (score >= 60) return 'text-yellow-700 font-bold';
  return 'text-red-700 font-bold';
};

const getScoreColorClass = (score) => {
  if (isNaN(score)) return 'text-gray-400 bg-gray-50 border-gray-200';
  if (score >= 80) return 'text-green-700 bg-green-50 border-green-200';
  if (score >= 70) return 'text-yellow-700 bg-yellow-50 border-yellow-200';
  return 'text-red-700 bg-red-50 border-red-200';
};

// --- DATA ENTRY FORM COMPONENT ---
const DetailedManualEntry = ({ onSubmit }) => {
  const [form, setForm] = useState({
    // Meta
    Week: '', Month: '', 'Store Code': '', 'Store Name': '', AM: '', DM: '',
    // Cash
    'Cash-1. Petty cash': '', 'Cash-2. Cashier cash': '', 'Cash-3. Daily sales': '', 
    'Cash-4. Bill payment': '', 'Cash-5. All cash must be securely stored in the safe.': '', 
    'Cash-6. Sales proceeds and safe cash must not be taken home under any circumstances.': '', 
    'Cash-7. Over Cash': '', 
    'Average Cash': '',
    // Inventory
    'Inventory-1. Stock accuracy - correct physical vs system level (Random Check)': '', 
    'Inventory-2. Proper stock level [Phy level ... %]': '', 
    'Inventory-3. Efficiency on stock displaying after receving within timeline': '', 
    'Inventory-4. Keeps box (Keep stock) - proper quantity and display': '', 
    'Inventory-5. Own use - spared own use being in good condition and proper quantity': '', 
    'Inventory-6. Product expiry date (F&B, FMCG, alchohol jel, cosmetic, battery, etc.)': '', 
    'Inventory-7. Correcness of keep box and top shelf display': '', 
    'Inventory-8. Stock room well organised,complete and accurate documentation, corrected receiving area, include Heavy rack': '', 
    'Inventory-9. Own use management and obsolete advertisement': '', 
    'Inventory-10. Cleanliness - gondola / floor / product / wall / store surrounding': '', 
    'Inventory-11. Checking WOF, SCB/SRD Physical Stock (Random Check)': '', 
    'Inventory-12. Non-move items were properly displayed.': '', 
    'Average Inventory': '',
    // Price Label
    'price label-1. Highlight keep box at price label': '', 
    'price label-2. The price tag matches the product.': '', 
    'price label-3. Details on price label': '', 
    'price label-4. Faded/ Yellow price label': '', 
    'price label-5. No Price label': '', 
    'price label-6. Price label not matching with the sytem': '', 
    'Average price label': '',
    // Merchandise
    'Merchandise-1. Advertising update - TV screen, CAD, Standee, POSM': '', 
    'Merchandise-- Correctness of product display': '',
    'Merchandise-- Empty space inside the gondola while there are stock left': '', 
    'Merchandise-- There are no products in Hooks or yellow baskets .': '', 
    'Merchandise-- Messy and unattractive display': '', 
    'Merchandise-- Season / Promotion / product highlight display and utilize promotion space': '', 
    'Merchandise-- New products - is being focused and displayed': '', 
    'Merchandise-- Correctness in fixture usage (hook, shelf, bar, devider, basket)': '', 
    'Merchandise-- Product & packaging broken, cracked, and fragile on sell area': '', 
    'Merchandise-- Product display at correct location': '', 
    'Merchandise-- Product fallen from shelf, hook': '', 
    'Merchandise-- The walkway not blocked by carton boxes': '', 
    'Merchandise-3. Highlighting Label - Sale / Bast Price / 1Yaer Warranty / Buy1 Get 1 Free / Broom with stick': '', 
    'Average Merchandise': '',
    // Facility
    'Facility-1. Lighting': '', 'Facility-2. Air conditioner': '', 'Facility-3. Zebex / QTA': '', 
    'Facility-4. Credit Card Machine': '', 'Facility-5. Price checker': '', 'Facility-6. CCTV': '', 
    'Facility-7. Label and paper printers': '', 'Facility-8. Tester board': '', 'Facility-9. In store radio': '', 
    'Facility-10. Store operation license': '', 'Facility-11. First aid box with medication type compliance': '', 
    'Facility-12. Signage : Directory sign, Vinyl, Pole sign, Sky dancer': '', 
    'Facility-13. Store atmosphere': '', 'Facility-14. In store signage is properly categorized and complete.': '', 
    'Average Facility': '',
    // Doc & Task
    'Document and Task-In-store logbooks—such as the entry-exit, void, and cash advance logs—must be fully recorded...': '', // Simplified key for brevity in UI, full key in submit
    'Document and Task-In-store logbooks—such as the entry-exit, void, and cash advance logs—must follow the guidelines...': '', 
    'Document and Task-Sup, Asst Sup. must keep the safe key...': '', 
    'Document and Task-Cashiers must complete mid-day sales closing...': '', 
    'Document and Task-All end-of-day or mid-day sales closings...': '', 
    'Document and Task-Staff must be properly and neatly dressed...': '', 
    'Document and Task-Cashiers must perform payment transactions...': '', 
    'Document and Task-Staff must greet customers...': '', 
    'Document and Task-Verify that staff demonstrate attentiveness...': '', 
    'Document and Task-Staff walk customers to the location...': '', 
    'Document and Task-Deposit sales to the bank before 2:00 PM.': '', 
    'Document and Task-Staff use their own cashier account': '', 
    'Document and Task-Voids follow procedure with supervisor check': '', 
    'Document and Task-Effective employee shift scheduling': '', 
    'Average Document and Task': '', 
    // Safety
    'Safety-Safety box key': '', 'Safety-Fire extinguishers': '', 'Safety-Fire emergency exit': '', 
    'Safety-Correctness of fire escaping map': '', 'Safety-Safety signage display correctly': '', 
    'Safety-Safe room': '', 'Safety-Ensure top boxes are stable and sealed before stacking': '', 
    'Safety-Blades of knives and saws must be securely sealed with clear tape before display': '', 
    'Safety-Lighters must be placed in a visible spot for the cashier to ensure safety': '', 
    'Safety-Check that the red-taped area in front of the electrical panel is clear and unobstructed': '', 
    'Average Safety': '',
    // Final
    '%': '', 'Final Grade': ''
  });

  const [activeSection, setActiveSection] = useState('meta');

  const handleChange = (e) => {
    setForm({...form, [e.target.name]: e.target.value});
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    onSubmit(form);
  };

  const renderSection = (title, fields, id) => (
    <div className={`border rounded-lg mb-4 overflow-hidden ${activeSection === id ? 'border-amber-400' : 'border-gray-200'}`}>
      <button 
        type="button"
        onClick={() => setActiveSection(activeSection === id ? '' : id)}
        className="w-full bg-gray-50 p-3 flex justify-between items-center text-sm font-bold text-gray-700 hover:bg-gray-100"
      >
        {title}
        {activeSection === id ? <ChevronUp className="w-4 h-4"/> : <ChevronDown className="w-4 h-4"/>}
      </button>
      {activeSection === id && (
        <div className="p-4 bg-white grid grid-cols-1 md:grid-cols-2 gap-4">
          {fields.map(field => {
             // Truncate long labels for UI but keep functionality
             const label = field.length > 50 ? field.substring(0, 48) + '...' : field;
             return (
              <div key={field} className="flex flex-col">
                <label className="text-xs text-gray-500 mb-1 truncate" title={field}>{label}</label>
                <input 
                  name={field} 
                  className="p-2 border rounded text-sm focus:ring-1 focus:ring-amber-500 outline-none" 
                  placeholder="Score"
                  onChange={handleChange}
                  value={form[field] || ''}
                />
              </div>
             );
          })}
        </div>
      )}
    </div>
  );

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      {renderSection("1. Store Information", ['Week', 'Month', 'Store Code', 'Store Name', 'AM', 'DM'], 'meta')}
      
      {renderSection("2. Cash Management", [
        'Cash-1. Petty cash', 'Cash-2. Cashier cash', 'Cash-3. Daily sales', 'Cash-4. Bill payment', 
        'Cash-5. All cash must be securely stored in the safe.', 'Cash-6. Sales proceeds and safe cash must not be taken home under any circumstances.', 'Cash-7. Over Cash', 'Average Cash'
      ], 'cash')}

      {renderSection("3. Inventory", [
        'Inventory-1. Stock accuracy - correct physical vs system level (Random Check)', 'Inventory-2. Proper stock level [Phy level ... %]', 
        'Inventory-3. Efficiency on stock displaying after receving within timeline', 'Inventory-4. Keeps box (Keep stock) - proper quantity and display', 
        'Inventory-5. Own use - spared own use being in good condition and proper quantity', 'Inventory-6. Product expiry date (F&B, FMCG, alchohol jel, cosmetic, battery, etc.)', 
        'Inventory-7. Correcness of keep box and top shelf display', 'Inventory-8. Stock room well organised,complete and accurate documentation, corrected receiving area, include Heavy rack', 
        'Inventory-9. Own use management and obsolete advertisement', 'Inventory-10. Cleanliness - gondola / floor / product / wall / store surrounding', 
        'Inventory-11. Checking WOF, SCB/SRD Physical Stock (Random Check)', 'Inventory-12. Non-move items were properly displayed.', 'Average Inventory'
      ], 'inv')}

      {renderSection("4. Price Label", [
        'price label-1. Highlight keep box at price label', 'price label-2. The price tag matches the product.', 'price label-3. Details on price label', 
        'price label-4. Faded/ Yellow price label', 'price label-5. No Price label', 'price label-6. Price label not matching with the sytem', 'Average price label'
      ], 'price')}

      {renderSection("5. Merchandise", [
        'Merchandise-1. Advertising update - TV screen, CAD, Standee, POSM', 'Merchandise-- Correctness of product display', 'Merchandise-- Empty space inside the gondola while there are stock left', 
        'Merchandise-- There are no products in Hooks or yellow baskets .', 'Merchandise-- Messy and unattractive display', 'Merchandise-- Season / Promotion / product highlight display and utilize promotion space', 
        'Merchandise-- New products - is being focused and displayed', 'Merchandise-- Correctness in fixture usage (hook, shelf, bar, devider, basket)', 'Merchandise-- Product & packaging broken, cracked, and fragile on sell area', 
        'Merchandise-- Product display at correct location', 'Merchandise-- Product fallen from shelf, hook', 'Merchandise-- The walkway not blocked by carton boxes', 
        'Merchandise-3. Highlighting Label - Sale / Bast Price / 1Yaer Warranty / Buy1 Get 1 Free / Broom with stick', 'Average Merchandise'
      ], 'merch')}

      {renderSection("6. Facility", [
        'Facility-1. Lighting', 'Facility-2. Air conditioner', 'Facility-3. Zebex / QTA', 'Facility-4. Credit Card Machine', 
        'Facility-5. Price checker', 'Facility-6. CCTV', 'Facility-7. Label and paper printers', 'Facility-8. Tester board', 
        'Facility-9. In store radio', 'Facility-10. Store operation license', 'Facility-11. First aid box with medication type compliance', 
        'Facility-12. Signage : Directory sign, Vinyl, Pole sign, Sky dancer', 'Facility-13. Store atmosphere', 'Facility-14. In store signage is properly categorized and complete.', 'Average Facility'
      ], 'fac')}

      {renderSection("7. Document & Task", [
        'Document and Task-In-store logbooks—such as the entry-exit, void, and cash advance logs—must be fully recorded...', 
        'Document and Task-In-store logbooks—such as the entry-exit, void, and cash advance logs—must follow the guidelines...', 
        'Document and Task-Sup, Asst Sup. must keep the safe key...', 
        'Document and Task-Cashiers must complete mid-day sales closing...', 
        'Document and Task-All end-of-day or mid-day sales closings...', 
        'Document and Task-Staff must be properly and neatly dressed...', 
        'Document and Task-Cashiers must perform payment transactions...', 
        'Document and Task-Staff must greet customers...', 
        'Document and Task-Verify that staff demonstrate attentiveness...', 
        'Document and Task-Staff walk customers to the location...', 
        'Document and Task-Deposit sales to the bank before 2:00 PM.', 
        'Document and Task-Staff use their own cashier account', 
        'Document and Task-Voids follow procedure with supervisor check', 
        'Document and Task-Effective employee shift scheduling', 
        'Average Document and Task'
      ], 'doc')}

      {renderSection("8. Safety", [
        'Safety-Safety box key', 'Safety-Fire extinguishers', 'Safety-Fire emergency exit', 'Safety-Correctness of fire escaping map', 
        'Safety-Safety signage display correctly', 'Safety-Safe room', 'Safety-Ensure top boxes are stable and sealed before stacking', 'Safety-Blades of knives and saws must be securely sealed with clear tape before display', 
        'Safety-Lighters must be placed in a visible spot for the cashier to ensure safety', 'Safety-Check that the red-taped area in front of the electrical panel is clear and unobstructed', 'Average Safety'
      ], 'safe')}

      <div className="bg-amber-50 p-4 rounded-lg border border-amber-200">
        <h3 className="font-bold text-amber-800 mb-3 text-sm uppercase tracking-wide">Final Results</h3>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          <input name="%" placeholder="Final Score %" className="p-2 border rounded text-sm font-bold text-gray-900" onChange={handleChange} required/>
          <input name="Final Grade" placeholder="Final Grade (A-D)" className="p-2 border rounded text-sm font-bold text-gray-900" onChange={handleChange} required/>
        </div>
      </div>

      <button type="submit" className="w-full bg-indigo-600 text-white p-3 rounded-lg font-bold hover:bg-indigo-700 flex justify-center items-center gap-2">
        <Save className="w-5 h-5"/> Save Audit Record
      </button>
    </form>
  );
};

// --- MAIN DASHBOARD COMPONENT ---

export default function App() {
  const [data, setData] = useState(initialData);
  const [activeTab, setActiveTab] = useState('weekly');
  const [filters, setFilters] = useState({ month: 'All', week: 'All', am: 'All', dm: 'All' });
  const fileInputRef = useRef(null);

  // --- CSV PARSING & UPLOAD LOGIC ---
  const handleFileUpload = (event) => {
    const file = event.target.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = (e) => {
      const text = e.target.result;
      const rows = text.split('\n').map(row => row.split(','));
      const headers = rows[0].map(h => h.replace(/^"|"$/g, '').trim());
      
      const parsedData = [];
      
      for (let i = 1; i < rows.length; i++) {
        const row = rows[i];
        if (row.length < 5) continue; 

        const rowObj = {};
        const failedItems = [];

        headers.forEach((header, index) => {
          let val = row[index] ? row[index].replace(/^"|"$/g, '').trim() : '';
          
          // Map Columns safely with flexible parsing
          if (header === 'Week') rowObj.week = parseInt(val) || 0;
          else if (header === 'Month') rowObj.month = val;
          else if (header === 'Store Code') rowObj.store_code = val;
          else if (header === 'Store Name') rowObj.store_name = val;
          else if (header === 'AM') rowObj.am = val;
          else if (header === 'DM') rowObj.dm = val;
          else if (header.includes('Average Cash')) rowObj.score_cash = parseFloat(val.replace('%','')) || 0;
          else if (header.includes('Average Inventory')) rowObj.score_inventory = parseFloat(val.replace('%','')) || 0;
          else if (header.includes('Average price label')) rowObj.score_pricelabel = parseFloat(val.replace('%','')) || 0;
          else if (header.includes('Average Merchandise')) rowObj.score_merchandise = parseFloat(val.replace('%','')) || 0;
          else if (header.includes('Average Facility')) rowObj.score_facility = parseFloat(val.replace('%','')) || 0;
          else if (header.includes('Average Document')) rowObj.score_doctask = parseFloat(val.replace('%','')) || 0;
          else if (header.includes('Average Safety')) rowObj.score_safety = parseFloat(val.replace('%','')) || 0;
          else if (header === '%' || header === 'Score') rowObj.score_final = parseFloat(val.replace('%','')) || 0;
          else if (header === 'Final Grade') rowObj.grade = val;
          
          // Failure Detection Logic
          const isQuestion = (header.includes('-') || header.includes('.')) && !header.toLowerCase().includes('average') && !header.toLowerCase().includes('score');
          // Treat '0', '0.00', and '-' as failure (0 score)
          const isFailed = val === '0' || val === '0.00' || val === '-';
          
          if (isQuestion && isFailed) {
             failedItems.push(header);
          }
        });

        if (rowObj.store_code) {
          rowObj.failed_items = failedItems;
          parsedData.push(rowObj);
        }
      }
      
      if (parsedData.length > 0) {
        setData(parsedData);
        alert(`Successfully imported ${parsedData.length} records!`);
        setActiveTab('weekly'); 
      } else {
        alert("No valid records found. Please check CSV format.");
      }
    };
    reader.readAsText(file);
  };

  const handleManualEntrySubmit = (formData) => {
    // Determine failed items from form data
    const failedItems = [];
    Object.keys(formData).forEach(key => {
        // If key contains '-' (question) and value is '0'
        if(key.includes('-') && formData[key] === '0') {
            failedItems.push(key);
        }
    });

    const newRecord = {
      week: parseInt(formData.Week) || 0,
      month: formData.Month,
      store_code: formData['Store Code'],
      store_name: formData['Store Name'],
      am: formData.AM,
      dm: formData.DM,
      score_cash: parseFloat(formData['Average Cash']) || 0,
      score_inventory: parseFloat(formData['Average Inventory']) || 0,
      score_pricelabel: parseFloat(formData['Average price label']) || 0,
      score_merchandise: parseFloat(formData['Average Merchandise']) || 0,
      score_facility: parseFloat(formData['Average Facility']) || 0,
      score_doctask: parseFloat(formData['Average Document and Task']) || 0,
      score_safety: parseFloat(formData['Average Safety']) || 0,
      score_final: parseFloat(formData['%']) || 0,
      grade: formData['Final Grade'],
      failed_items: failedItems
    };
    setData([...data, newRecord]);
    alert("Record Added Successfully!");
  };

  // --- FILTER LOGIC ---
  const availableWeeks = useMemo(() => [...new Set(data.filter(d => filters.month === 'All' || d.month === filters.month).map(d => d.week))].sort((a,b)=>b-a), [data, filters.month]);
  
  const availableAMs = useMemo(() => {
    let d = data;
    if(filters.month !== 'All') d = d.filter(r => r.month === filters.month);
    if(activeTab === 'weekly' && filters.week !== 'All') d = d.filter(r => r.week === parseInt(filters.week));
    return [...new Set(d.map(r => r.am))].sort();
  }, [data, filters.month, filters.week, activeTab]);

  const availableDMs = useMemo(() => {
    let d = data;
    if(filters.am !== 'All') d = d.filter(r => r.am === filters.am);
    if(filters.month !== 'All') d = d.filter(r => r.month === filters.month);
    return [...new Set(d.map(r => r.dm))].sort();
  }, [data, filters.am, filters.month]);

  const handleFilterChange = (key, value) => {
    setFilters(prev => {
      const newF = { ...prev, [key]: value };
      if (key === 'am') newF.dm = 'All';
      return newF;
    });
  };

  const filteredData = useMemo(() => {
    return data.filter(item => {
      const m = filters.month === 'All' || item.month === filters.month;
      const w = activeTab === 'weekly' ? (filters.week === 'All' || item.week === parseInt(filters.week)) : true;
      const a = filters.am === 'All' || item.am === filters.am;
      const d = filters.dm === 'All' || item.dm === filters.dm;
      return m && w && a && d;
    });
  }, [data, filters, activeTab]);

  // --- KPI CALCULATIONS ---
  const totalAudits = filteredData.length;
  const avgScore = totalAudits ? (filteredData.reduce((a,c) => a+c.score_final,0)/totalAudits).toFixed(1) : 0;
  
  // --- WEEKLY DASHBOARD (RESTORED DETAILED VERSION) ---
  const renderWeeklyDashboard = () => {
    const categories = [
      { name: 'Cash', key: 'score_cash' },
      { name: 'Inventory', key: 'score_inventory' },
      { name: 'Price Label', key: 'score_pricelabel' },
      { name: 'Merchandise', key: 'score_merchandise' },
      { name: 'Facility', key: 'score_facility' },
      { name: 'SOP & Task', key: 'score_doctask' },
      { name: 'Safety', key: 'score_safety' },
    ];

    const categoryData = categories.map(cat => ({
      name: cat.name,
      score: filteredData.length 
        ? (filteredData.reduce((acc, curr) => acc + curr[cat.key], 0) / filteredData.length).toFixed(1) 
        : 0
    })).sort((a, b) => b.score - a.score);

    const gradeCounts = filteredData.reduce((acc, curr) => {
      acc[curr.grade] = (acc[curr.grade] || 0) + 1;
      return acc;
    }, {});
    
    const pieData = [
      { name: 'Grade S', value: gradeCounts['S'] || 0, fill: '#15803d' }, 
      { name: 'Grade A', value: gradeCounts['A'] || 0, fill: '#22c55e' }, 
      { name: 'Grade B', value: gradeCounts['B'] || 0, fill: '#eab308' }, 
      { name: 'Grade C', value: gradeCounts['C'] || 0, fill: '#f97316' }, 
      { name: 'Grade D', value: gradeCounts['D'] || 0, fill: '#ef4444' }  
    ].filter(d => d.value > 0);

    const failureCategories = Object.entries(filteredData.reduce((acc, row) => {
      row.failed_items.forEach(item => {
        let cat = item.split('-')[0].trim();
        if (cat.toLowerCase() === 'price label') cat = 'Price Label';
        if (cat === 'Document and Task') cat = 'SOP & Task';
        acc[cat] = (acc[cat] || 0) + 1;
      });
      return acc;
    }, {})).map(([name, count]) => ({ name, count })).sort((a, b) => b.count - a.count);

    const topTierName = pieData.length > 0 ? pieData[0].name : 'N/A';
    const topTierCount = pieData.length > 0 ? pieData[0].value : 0;
    const lowestCategory = categoryData[0]?.name || 'N/A';
    const topCategory = categoryData[categoryData.length-1]?.name || 'N/A';
    
    const passCount = (gradeCounts['S']||0) + (gradeCounts['A']||0) + (gradeCounts['B']||0);
    const passRate = totalAudits ? ((passCount/totalAudits)*100).toFixed(0) : 0;

    const periodText = filters.week === 'All' ? `Across all weeks` : `In Week ${filters.week}`;
    const monthContext = filters.month === 'All' ? 'overall' : `of ${filters.month}`;
    const narrative = `${periodText} ${monthContext}, we audited ${totalAudits} stores. The results show a Pass Rate of ${passRate}%, with ${topTierCount} stores achieving ${topTierName} excellence. However, ${pieData.find(d => d.name === 'Grade D')?.value || 0} stores fell into the critical Grade D category. Performance is strongest in ${topCategory}, while immediate attention is required in ${lowestCategory} compliance.`;

    const storeChartData = [...filteredData].sort((a, b) => b.score_final - a.score_final).slice(0, 10);

    return (
      <div className="space-y-8 animate-in fade-in duration-500">
        <div className="bg-white p-6 rounded-xl shadow-sm border-l-4 border-amber-500">
          <h2 className="text-xl font-bold text-gray-900 flex items-center gap-2 mb-2">
            <FileText className="w-6 h-6 text-amber-500" />
            Executive Summary: {filters.week === 'All' ? 'Cumulative' : `Week ${filters.week}`} Performance
          </h2>
          <p className="text-gray-600 text-lg leading-relaxed">{narrative}</p>
        </div>

        <div className="grid grid-cols-1 md:grid-cols-4 gap-6">
          <StatCard title="Audit Coverage" value={`${totalAudits} Stores`} subtext={filters.week === 'All' ? "Total Audits" : "Weekly Audits"} icon={Store} colorClass="bg-gray-800 text-gray-800" />
          <StatCard title="Avg Network Score" value={`${avgScore}%`} subtext="Target: 85%" icon={TrendingUp} colorClass="bg-amber-500 text-amber-500" />
          <StatCard title="Weakest Area" value={lowestCategory} subtext="Needs Improvement" icon={AlertCircle} colorClass="bg-red-600 text-red-600" />
          <StatCard title="Grade A/S Count" value={(gradeCounts['S']||0)+(gradeCounts['A']||0)} subtext="High Performers" icon={CheckCircle} colorClass="bg-green-600 text-green-600" />
        </div>

        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-200">
             <h3 className="text-lg font-bold text-gray-800 mb-2">Overall Result Distribution</h3>
             <div className="h-64 w-full relative">
              <ResponsiveContainer width="100%" height="100%">
                <PieChart>
                  <Pie data={pieData} cx="50%" cy="50%" innerRadius={60} outerRadius={80} paddingAngle={5} dataKey="value">
                    {pieData.map((entry, index) => <Cell key={`cell-${index}`} fill={entry.fill} />)}
                  </Pie>
                  <Tooltip />
                  <Legend verticalAlign="bottom" height={36}/>
                </PieChart>
              </ResponsiveContainer>
              <div className="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 text-center pointer-events-none pb-8">
                <span className="text-3xl font-bold text-gray-800">{totalAudits}</span>
                <p className="text-xs text-gray-500">Audits</p>
              </div>
            </div>
          </div>

          <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-200 lg:col-span-2">
            <h3 className="text-lg font-bold text-gray-800 mb-4">Store Performance Rankings (Top 10)</h3>
            <div className="h-72 w-full">
              <ResponsiveContainer width="100%" height="100%">
                <BarChart data={storeChartData} layout="vertical" margin={{ left: 20, right: 30, top: 10 }}>
                  <CartesianGrid strokeDasharray="3 3" horizontal={false} />
                  <XAxis type="number" domain={[0, 100]} hide />
                  <YAxis dataKey="store_name" type="category" width={60} tick={{ fontSize: 12, fontWeight: 600 }} />
                  <Tooltip cursor={{fill: '#f3f4f6'}} />
                  <Bar dataKey="score_final" radius={[0, 4, 4, 0]} barSize={24}>
                     {storeChartData.map((entry, index) => (
                      <Cell key={`cell-${index}`} fill={entry.score_final >= 80 ? '#22c55e' : entry.score_final >= 60 ? '#eab308' : '#ef4444'} />
                    ))}
                  </Bar>
                </BarChart>
              </ResponsiveContainer>
            </div>
          </div>
        </div>

        <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-200">
             <div className="mb-4 flex justify-between items-center">
               <h3 className="text-lg font-bold text-gray-800">Category Performance</h3>
               <span className="text-xs font-semibold px-2 py-1 bg-gray-100 rounded text-gray-600">Avg Scores</span>
             </div>
             <div className="h-80 w-full">
              <ResponsiveContainer width="100%" height="100%">
                <BarChart data={categoryData} layout="vertical" margin={{ left: 40, right: 20 }}>
                  <CartesianGrid strokeDasharray="3 3" horizontal={false} />
                  <XAxis type="number" domain={[0, 100]} hide />
                  <YAxis dataKey="name" type="category" width={100} tick={{ fontSize: 11, fill: '#374151' }} />
                  <Tooltip />
                  <Bar dataKey="score" fill="#f59e0b" radius={[0, 4, 4, 0]} barSize={20} label={{ position: 'insideRight', fill: '#fff', fontSize: 11, fontWeight: 'bold', dx: -5 }} />
                </BarChart>
              </ResponsiveContainer>
             </div>
          </div>

          <div className="bg-white p-6 rounded-xl shadow-sm border border-gray-200">
            <div className="mb-4">
              <h3 className="text-lg font-bold text-gray-800 flex items-center gap-2 text-red-600">
                <AlertCircle className="w-5 h-5" />
                Top Failure Categories
              </h3>
              <p className="text-sm text-gray-500">Count of Zero scores on critical 5-point items</p>
            </div>
            <div className="h-80 w-full">
              <ResponsiveContainer width="100%" height="100%">
                <BarChart data={failureCategories} layout="vertical" margin={{ left: 10, right: 10 }}>
                  <CartesianGrid strokeDasharray="3 3" horizontal={false} />
                  <XAxis type="number" allowDecimals={false} hide />
                  <YAxis dataKey="name" type="category" width={100} tick={{ fontSize: 11, fill: '#374151' }} interval={0} />
                  <Tooltip />
                  <Bar dataKey="count" fill="#ef4444" radius={[0, 4, 4, 0]} barSize={20} label={{ position: 'insideRight', fill: '#fff', fontSize: 11, fontWeight: 'bold', dx: -5 }} />
                </BarChart>
              </ResponsiveContainer>
            </div>
          </div>
        </div>

        <div className="bg-white rounded-xl shadow-sm border border-gray-200 overflow-hidden">
          <div className="px-6 py-4 border-b border-gray-200 bg-gray-50 flex justify-between items-center">
            <h3 className="text-lg font-bold text-gray-800">Detailed Audit Log</h3>
            <span className="text-sm text-gray-500 font-medium bg-gray-100 px-3 py-1 rounded-full">{filteredData.length} records</span>
          </div>
          <div className="overflow-x-auto">
            <table className="w-full text-sm text-left whitespace-nowrap">
              <thead className="text-xs text-gray-600 uppercase bg-gray-100 border-b border-gray-200">
                <tr>
                  <th className="px-4 py-3 sticky left-0 bg-gray-100 font-bold z-10">Store</th>
                  <th className="px-4 py-3 font-bold">AM</th>
                  <th className="px-4 py-3 text-center font-bold">Cash</th>
                  <th className="px-4 py-3 text-center font-bold">Inv</th>
                  <th className="px-4 py-3 text-center font-bold">Price</th>
                  <th className="px-4 py-3 text-center font-bold">Merch</th>
                  <th className="px-4 py-3 text-center font-bold">Facility</th>
                  <th className="px-4 py-3 text-center font-bold">SOP</th>
                  <th className="px-4 py-3 text-center font-bold">Safety</th>
                  <th className="px-4 py-3 text-center font-extrabold text-gray-900 bg-yellow-50">Final Score</th>
                  <th className="px-4 py-3 text-center font-extrabold text-gray-900 bg-yellow-50">Grade</th>
                </tr>
              </thead>
              <tbody>
                {filteredData.map((row, idx) => (
                  <tr key={idx} className="bg-white border-b hover:bg-gray-50 transition-colors">
                    <td className="px-4 py-3 font-semibold text-gray-900 sticky left-0 bg-white shadow-sm z-10">
                      {row.store_name} <span className="text-gray-400 font-normal ml-1">({row.store_code})</span>
                    </td>
                    <td className="px-4 py-3 text-gray-600 max-w-xs truncate">{row.am}</td>
                    <td className={`px-4 py-3 text-center ${getScoreColor(row.score_cash)}`}>{row.score_cash}%</td>
                    <td className={`px-4 py-3 text-center ${getScoreColor(row.score_inventory)}`}>{row.score_inventory}%</td>
                    <td className={`px-4 py-3 text-center ${getScoreColor(row.score_pricelabel)}`}>{row.score_pricelabel}%</td>
                    <td className={`px-4 py-3 text-center ${getScoreColor(row.score_merchandise)}`}>{row.score_merchandise}%</td>
                    <td className={`px-4 py-3 text-center ${getScoreColor(row.score_facility)}`}>{row.score_facility}%</td>
                    <td className={`px-4 py-3 text-center ${getScoreColor(row.score_doctask)}`}>{row.score_doctask}%</td>
                    <td className={`px-4 py-3 text-center ${getScoreColor(row.score_safety)}`}>{row.score_safety}%</td>
                    <td className="px-4 py-3 text-center bg-yellow-50/50">
                      <span className={`text-lg ${getScoreColor(row.score_final)}`}>{row.score_final}%</span>
                    </td>
                    <td className="px-4 py-3 text-center bg-yellow-50/50">
                      <span className={`px-3 py-1.5 rounded-lg text-sm font-bold border shadow-sm ${getGradeColor(row.grade)}`}>
                        {row.grade}
                      </span>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </div>
      </div>
    );
  };

  // --- MONTHLY DASHBOARD ---
  const renderMonthlyPerformance = () => {
    // Determine scope from filters
    const isGlobal = filters.am === 'All';
    const groupKey = isGlobal ? 'am' : 'dm';
    const monthTitle = filters.month === 'All' ? 'All Months' : filters.month;

    // Filter Data Logic
    const viewData = filteredData; 

    // KPI Calcs for Monthly View
    const totalAuditsMonthly = viewData.length;
    const avgGlobalScoreMonthly = totalAuditsMonthly ? (viewData.reduce((acc, curr) => acc + curr.score_final, 0) / totalAuditsMonthly).toFixed(1) : 0;
    const totalCriticalRisksMonthly = viewData.reduce((acc, curr) => acc + curr.failed_items.length, 0);
    
    // Weakest Area
    const categories = ['score_cash', 'score_inventory', 'score_pricelabel', 'score_merchandise', 'score_facility', 'score_doctask', 'score_safety'];
    const categoryScores = categories.map(cat => {
      const avg = totalAuditsMonthly ? (viewData.reduce((acc, curr) => acc + curr[cat], 0) / totalAuditsMonthly) : 0;
      return { name: cat.replace('score_', '').replace('pricelabel','Price').replace('doctask','SOP'), score: avg };
    }).sort((a,b) => a.score - b.score);
    const weakestCategory = categoryScores.length > 0 ? categoryScores[0] : { name: 'N/A', score: 0 };

    // Specific Failures
    const specificFailures = {};
    viewData.forEach(row => {
      row.failed_items.forEach(item => {
        let cleanText = item.substring(item.indexOf('-') + 1).trim(); 
        if(cleanText.length > 50) cleanText = cleanText.substring(0, 50) + '...';
        specificFailures[cleanText] = (specificFailures[cleanText] || 0) + 1;
      });
    });
    const topSpecificFailures = Object.entries(specificFailures).map(([name, count]) => ({ name, count })).sort((a,b) => b.count - a.count).slice(0, 5);

    // PIC Data
    const picData = Object.values(viewData.reduce((acc, curr) => {
      const picName = curr[groupKey];
      if (!picName || picName === '0' || picName === '-') return acc;

      if (!acc[picName]) {
        acc[picName] = {
          name: picName,
          count: 0,
          totalScore: 0,
          grades: { S:0, A:0, B:0, C:0, D:0 },
          issues: {}
        };
      }
      
      const pic = acc[picName];
      pic.count += 1;
      pic.totalScore += curr.score_final;
      pic.grades[curr.grade] = (pic.grades[curr.grade] || 0) + 1;
      if (!pic.audits) pic.audits = [];
      pic.audits.push({ week: curr.week, score: curr.score_final, store_code: curr.store_code, failed_items: curr.failed_items });
      
      curr.failed_items.forEach(item => {
        let issueText = item.substring(item.indexOf('-') + 1).trim();
        pic.issues[issueText] = (pic.issues[issueText] || 0) + 1;
      });
      return acc;
    }, {})).map(pic => {
      const avg = pic.totalScore / pic.count;
      const sortedIssues = Object.entries(pic.issues).sort((a,b) => b[1] - a[1]);
      const topIssue = sortedIssues.length > 0 ? sortedIssues[0] : ['No Critical Issues', 0];
      const trendData = pic.audits.sort((a,b) => a.week - b.week).map((a, i) => ({ week: i, score: a.score }));
      
      // Repeat Offense Logic: 
      let repeatCount = 0;
      const storeFailures = {}; // store_code -> { issue -> count }
      pic.audits.forEach(a => {
         if(!storeFailures[a.store_code]) storeFailures[a.store_code] = {};
         a.failed_items.forEach(f => {
             let t = f.substring(f.indexOf('-') + 1).trim();
             storeFailures[a.store_code][t] = (storeFailures[a.store_code][t] || 0) + 1;
         });
      });
      Object.values(storeFailures).forEach(issues => {
          Object.values(issues).forEach(c => { if(c > 1) repeatCount++; });
      });

      return {
        name: pic.name, count: pic.count, avgScore: avg, avgScoreDisplay: avg.toFixed(1),
        trend: trendData, topIssueName: topIssue[0], topIssueCount: topIssue[1],
        repeatOffenses: repeatCount, grades: pic.grades, isVacant: pic.name.toLowerCase().includes('vacant')
      };
    }).sort((a,b) => b.avgScore - a.avgScore);

    return (
      <div className="space-y-8 animate-in fade-in duration-500">
        <div className="grid grid-cols-1 md:grid-cols-4 gap-6">
          <ScoreCard title="Average Score" value={`${avgGlobalScoreMonthly}%`} subtext="Target: 80%" subColor={parseFloat(avgGlobalScoreMonthly) >= 80 ? "text-green-600" : "text-red-600"} />
          <ScoreCard title="Audit Coverage" value={`${totalAuditsMonthly} Audits`} subtext="Total Completed" subColor="text-blue-600" />
          <ScoreCard title="Weakest Area" value={weakestCategory.name} subtext="Lowest Avg" highlightValue subColor="text-red-600" />
          <ScoreCard title="Critical Failures" value={totalCriticalRisksMonthly} subtext="Total Incidents" subColor="text-red-600" />
        </div>

        <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm">
            <h3 className="font-bold text-gray-900 mb-4">Performance vs Volume</h3>
            <div className="h-80"><ResponsiveContainer><ScatterChart margin={{top:10, right:10, bottom:10, left:0}}>
              <CartesianGrid strokeDasharray="3 3"/>
              <XAxis type="number" dataKey="count" name="Audits" label={{value:'Volume', position:'bottom'}}/>
              <YAxis type="number" dataKey="avgScore" name="Score" domain={[0,100]} label={{value:'Score', angle:-90, position:'insideLeft'}}/>
              <Tooltip cursor={{strokeDasharray:'3 3'}} content={({active, payload})=>{
                 if(active && payload && payload.length) return <div className="bg-white p-2 border shadow rounded text-xs"><b>{payload[0].payload.name}</b><br/>Score: {payload[0].payload.avgScoreDisplay}%<br/>Vol: {payload[0].payload.count}</div>;
                 return null;
              }}/>
              <Scatter data={picData} fill="#f59e0b"><Cell fill="#f59e0b"/></Scatter>
            </ScatterChart></ResponsiveContainer></div>
          </div>

          <div className="bg-white p-6 rounded-xl border border-gray-200 shadow-sm">
            <h3 className="font-bold text-gray-900 mb-4 flex items-center gap-2"><AlertTriangle className="w-5 h-5 text-red-600"/> Top 5 Specific Critical Failures</h3>
            <div className="h-80"><ResponsiveContainer><BarChart data={topSpecificFailures} layout="vertical" margin={{left:0, right:30}}><XAxis type="number" hide/><YAxis dataKey="name" type="category" width={220} tick={{fontSize:10}} interval={0}/><Bar dataKey="count" fill="#ef4444" radius={[0,4,4,0]} barSize={20} label={{position:'right', fill:'#ef4444'}}/></BarChart></ResponsiveContainer></div>
          </div>
        </div>

        <div className="bg-white rounded-xl border border-gray-200 overflow-hidden">
          <div className="px-6 py-4 border-b bg-gray-50 flex justify-between items-center">
            <h3 className="font-bold text-gray-800">PIC Performance Matrix</h3>
            <div className="flex items-center gap-2 text-xs text-gray-500"><HelpCircle className="w-4 h-4"/> Repeat Offense: Same store failed same item &gt;1 time</div>
          </div>
          <div className="overflow-x-auto">
            <table className="w-full text-sm text-left">
              <thead className="bg-gray-100 text-xs text-gray-600 uppercase">
                <tr>
                  <th className="px-6 py-3 font-bold">Manager</th>
                  <th className="px-6 py-3 text-center font-bold">Vol</th>
                  <th className="px-6 py-3 text-center font-bold">Avg Score</th>
                  <th className="px-6 py-3 text-center font-bold">Trend</th>
                  <th className="px-6 py-3 font-bold">Most Frequent Failure</th>
                  <th className="px-6 py-3 text-center font-bold">Repeat Offenses</th>
                </tr>
              </thead>
              <tbody className="divide-y divide-gray-100">
                {picData.map((pic,i) => (
                  <tr key={i} className="hover:bg-gray-50">
                    <td className="px-6 py-4 font-medium">{pic.name}</td>
                    <td className="px-6 py-4 text-center">{pic.count}</td>
                    <td className="px-6 py-4 text-center"><span className={`px-2 py-1 rounded text-xs font-bold border ${getScoreColorClass(parseFloat(pic.avgScoreDisplay))}`}>{pic.avgScoreDisplay}%</span></td>
                    <td className="px-6 py-4"><div className="flex justify-center"><Sparkline data={pic.trend}/></div></td>
                    <td className="px-6 py-4 text-xs text-red-600 font-medium truncate max-w-xs" title={pic.topIssueName}>{pic.topIssueName} ({pic.topIssueCount})</td>
                    <td className="px-6 py-4 text-center">
                      {pic.repeatOffenses > 0 ? (
                        <div className="inline-flex items-center gap-1 text-red-600 bg-red-50 px-2 py-1 rounded-full text-xs font-bold border border-red-100"><AlertTriangle className="w-3 h-3" />{pic.repeatOffenses}</div>
                      ) : (<span className="text-gray-400 text-xs">-</span>)}
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </div>
      </div>
    );
  };

  // --- DATA MANAGEMENT VIEW ---
  const renderDataManagement = () => (
    <div className="bg-white p-8 rounded-xl shadow-sm border border-gray-200 max-w-4xl mx-auto mt-6 space-y-8 animate-in fade-in">
      <div className="text-center">
        <h2 className="text-2xl font-bold text-gray-900">Manage Audit Data</h2>
        <p className="text-gray-500">Import new audits via CSV or manually enter summary records.</p>
      </div>

      <div className="grid grid-cols-1 md:grid-cols-2 gap-8">
        <div className="p-6 border-2 border-dashed border-gray-300 rounded-xl hover:border-amber-500 transition-colors text-center">
          <Upload className="w-12 h-12 text-gray-400 mx-auto mb-4"/>
          <h3 className="font-semibold text-gray-900">Import CSV</h3>
          <p className="text-xs text-gray-500 mb-4">Upload standard "Store Audit Raw" file</p>
          <input type="file" ref={fileInputRef} onChange={handleFileUpload} className="hidden" accept=".csv" />
          <button onClick={() => fileInputRef.current.click()} className="bg-amber-500 text-white px-4 py-2 rounded-lg font-medium hover:bg-amber-600 w-full">Select File</button>
        </div>

        <div className="p-6 border border-gray-200 rounded-xl bg-gray-50">
          <div className="flex items-center gap-2 mb-4">
            <Table className="w-5 h-5 text-gray-600"/>
            <h3 className="font-semibold text-gray-900">Current Data</h3>
          </div>
          <p className="text-sm text-gray-600 mb-4">Currently loaded: <span className="font-bold">{data.length}</span> records.</p>
          <button onClick={() => { if(confirm('Clear all data?')) setData([]); }} className="text-red-600 text-xs hover:underline">Clear Data</button>
        </div>
      </div>

      <div className="border-t pt-6">
        <h3 className="font-bold text-gray-900 mb-4 flex items-center gap-2"><Plus className="w-4 h-4"/> Manual Entry</h3>
        <DetailedManualEntry onSubmit={handleManualEntrySubmit} />
      </div>
    </div>
  );

  return (
    <div className="min-h-screen bg-gray-50 p-6 font-sans text-gray-900">
      <div className="max-w-7xl mx-auto space-y-6">
        <div className="flex flex-col md:flex-row justify-between items-start md:items-center gap-4 border-b border-gray-200 pb-6">
          <div>
            <h1 className="text-3xl font-extrabold text-gray-900 flex items-center gap-3"><LayoutDashboard className="w-10 h-10 text-amber-500" /> Store Audit Executive Summary</h1>
            <p className="text-gray-500 mt-1 text-lg">Operational performance overview</p>
          </div>
          <div className="bg-white p-1 rounded-lg border border-gray-200 shadow-sm flex">
            <button onClick={() => setActiveTab('weekly')} className={`px-4 py-2 rounded-md text-sm font-bold transition-all ${activeTab === 'weekly' ? 'bg-amber-500 text-white shadow' : 'text-gray-600 hover:bg-gray-100'}`}>Weekly</button>
            <button onClick={() => setActiveTab('ytd')} className={`px-4 py-2 rounded-md text-sm font-bold transition-all ${activeTab === 'ytd' ? 'bg-amber-500 text-white shadow' : 'text-gray-600 hover:bg-gray-100'}`}>Monthly</button>
            <button onClick={() => setActiveTab('data')} className={`px-4 py-2 rounded-md text-sm font-bold transition-all ${activeTab === 'data' ? 'bg-indigo-600 text-white shadow' : 'text-gray-600 hover:bg-gray-100'}`}>Manage Data</button>
          </div>
        </div>

        {activeTab !== 'data' && (
          <div className="bg-white p-4 rounded-xl shadow-sm border border-gray-200 flex flex-wrap gap-4 items-center">
            <div className="flex items-center gap-2 text-gray-800 mr-2 bg-amber-100 px-3 py-1 rounded-md"><Filter className="w-4 h-4 text-amber-700" /><span className="text-sm font-bold uppercase tracking-wider text-amber-800">Filters:</span></div>
            <select value={filters.month} onChange={(e) => handleFilterChange('month', e.target.value)} className="bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded block w-32 p-2"><option value="All">All Months</option>{[...new Set(data.map(d => d.month))].map(m => <option key={m} value={m}>{m}</option>)}</select>
            {activeTab === 'weekly' && <select value={filters.week} onChange={(e) => handleFilterChange('week', e.target.value)} className="bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded block w-24 p-2"><option value="All">All Weeks</option>{availableWeeks.map(w => <option key={w} value={w}>Week {w}</option>)}</select>}
            <select value={filters.am} onChange={(e) => handleFilterChange('am', e.target.value)} className="bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded block w-48 p-2"><option value="All">All Areas</option>{availableAMs.map(a => <option key={a} value={a}>{a}</option>)}</select>
            <select value={filters.dm} onChange={(e) => handleFilterChange('dm', e.target.value)} className="bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded block w-48 p-2"><option value="All">All Divisions</option>{availableDMs.map(d => <option key={d} value={d}>{d}</option>)}</select>
          </div>
        )}

        {activeTab === 'weekly' && renderWeeklyDashboard()}
        {activeTab === 'ytd' && renderMonthlyPerformance()}
        {activeTab === 'data' && renderDataManagement()}
      </div>
    </div>
  );
}