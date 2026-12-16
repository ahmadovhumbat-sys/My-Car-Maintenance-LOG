import React, { useState, useEffect, useMemo } from 'react';
import {
  StyleSheet,
  Text,
  View,
  ScrollView,
  TouchableOpacity,
  TextInput,
  Modal,
  SafeAreaView,
  StatusBar,
  Alert,
  Share,
  Platform,
} from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';
 
const STORAGE_KEY = '@auto_journal_to_v1';
 
const CATEGORIES = [
  { id: 'engine', name: 'Двигатель и масло', icon: '🛢️' },
  { id: 'transmission', name: 'Трансмиссия / АКПП / РКПП', icon: '⚙️' },
  { id: 'cooling', name: 'Система охлаждения / Антифриз', icon: '❄️' },
  { id: 'brakes', name: 'Тормозная система', icon: '🛑' },
  { id: 'suspension', name: 'Подвеска и рулевое', icon: '🔩' },
  { id: 'filters', name: 'Фильтры и топливная система', icon: '⛽' },
  { id: 'electric', name: 'Электрика и свет', icon: '⚡' },
  { id: 'tires', name: 'Шины и диски', icon: '🛞' },
  { id: 'other', name: 'Прочее', icon: '🔧' },
];
 
const CURRENCIES = ['AZN ₼', 'USD $', 'RUB ₽', 'EUR €'];
 
const INITIAL_DATA = {
  vehicles: [
    {
      id: 'v1',
      makeModel: 'Lexus LX 570',
      year: '2018',
      plate: '10-AA-570',
      vin: 'JTJHY00W...',
      engine: '3UR-FE 5.7L V8',
      odometer: 124500,
      tankCapacity: '93',
      notes: 'Масло 5W-30, объём картера 7.5 л',
    },
  ],
  activeVehicleId: 'v1',
  currency: 'AZN ₼',
  logs: [
    {
      id: 'l1',
      vehicleId: 'v1',
      date: '2026-12-10',
      mileage: 124000,
      categoryId: 'engine',
      title: 'Замена масла ДВС и масляного фильтра',
      parts: 'Toyota 5W-30 (7.5 л), фильтр 04152-YZZA4',
      tools: 'Динамометрический ключ 40 Нм, головка на 14, съёмник фильтра',
      partsCost: 145,
      laborCost: 0,
      totalCost: 145,
      performer: 'diy',
      notes: 'Сливная пробка затянута с моментом 40 Нм, установлена новая шайба.',
    },
  ],
  schedules: [
    {
      id: 's1',
      vehicleId: 'v1',
      title: 'Замена масла ДВС и фильтра',
      categoryId: 'engine',
      intervalKm: 5000,
      intervalMonths: 6,
      lastDoneKm: 124000,
      lastDoneDate: '2026-12-10',
    },
    {
      id: 's2',
      vehicleId: 'v1',
      title: 'Замена антифриза',
      categoryId: 'cooling',
      intervalKm: 40000,
      intervalMonths: 24,
      lastDoneKm: 90000,
      lastDoneDate: '2025-06-01',
    },
  ],
};
 
export default function App() {
  const [data, setData] = useState(INITIAL_DATA);
  const [activeTab, setActiveTab] = useState('garage'); // garage | log | schedule | stats
  const [darkMode, setDarkMode] = useState(false);
 
  // Фильтры журнала ТО
  const [searchQuery, setSearchQuery] = useState('');
  const [selectedCategoryFilter, setSelectedCategoryFilter] = useState('all');
 
  // Модальные окна
  const [odoModalVisible, setOdoModalVisible] = useState(false);
  const [newOdoValue, setNewOdoValue] = useState('');
 
  const [carModalVisible, setCarModalVisible] = useState(false);
  const [editingCarId, setEditingCarId] = useState(null);
  const [carForm, setCarForm] = useState({
    makeModel: '',
    year: '',
    plate: '',
    vin: '',
    engine: '',
    odometer: '',
    tankCapacity: '',
    notes: '',
  });
 
  const [logModalVisible, setLogModalVisible] = useState(false);
  const [logForm, setLogForm] = useState({
    date: new Date().toISOString().slice(0, 10),
    mileage: '',
    categoryId: 'engine',
    title: '',
    parts: '',
    tools: '',
    partsCost: '',
    laborCost: '',
    performer: 'diy',
    notes: '',
  });
 
  const [scheduleModalVisible, setScheduleModalVisible] = useState(false);
  const [scheduleForm, setScheduleForm] = useState({
    title: '',
    categoryId: 'engine',
    intervalKm: '5000',
    intervalMonths: '6',
    lastDoneKm: '',
    lastDoneDate: new Date().toISOString().slice(0, 10),
  });
 
  useEffect(() =&gt; {
    (async () =&gt; {
      try {
        const raw = await AsyncStorage.getItem(STORAGE_KEY);
        if (raw) {
          setData(JSON.parse(raw));
        }
      } catch (e) {
        console.warn('Ошибка чтения хранилища', e);
      }
    })();
  }, []);
 
  const persistData = async (nextData) =&gt; {
    setData(nextData);
    try {
      await AsyncStorage.setItem(STORAGE_KEY, JSON.stringify(nextData));
    } catch (e) {
      console.warn('Ошибка записи хранилища', e);
    }
  };
 
  const activeCar = useMemo(
    () =&gt; data.vehicles.find((v) =&gt; v.id === data.activeVehicleId) || data.vehicles[0],
    [data]
  );
 
  const currencySymbol = useMemo(() =&gt; {
    const parts = (data.currency || 'AZN ₼').split(' ');
    return parts[1] || parts[0];
  }, [data.currency]);
 
  const carLogs = useMemo(() =&gt; {
    if (!activeCar) return [];
    return data.logs
      .filter((l) =&gt; l.vehicleId === activeCar.id)
      .filter((l) =&gt; {
        if (selectedCategoryFilter !== 'all' &amp;&amp; l.categoryId !== selectedCategoryFilter) {
          return false;
        }
        if (!searchQuery.trim()) return true;
        const q = searchQuery.toLowerCase();
        return (
          (l.title || '').toLowerCase().includes(q) ||
          (l.parts || '').toLowerCase().includes(q) ||
          (l.tools || '').toLowerCase().includes(q) ||
          (l.notes || '').toLowerCase().includes(q)
        );
      })
      .sort((a, b) =&gt; (b.mileage || 0) - (a.mileage || 0));
  }, [data.logs, activeCar, selectedCategoryFilter, searchQuery]);
 
  const carSchedules = useMemo(() =&gt; {
    if (!activeCar) return [];
    return data.schedules.filter((s) =&gt; s.vehicleId === activeCar.id);
  }, [data.schedules, activeCar]);
 
  // --- Действия с гаражом ---
  const openAddCar = () =&gt; {
    setEditingCarId(null);
    setCarForm({
      makeModel: '',
      year: '',
      plate: '',
      vin: '',
      engine: '',
      odometer: '',
      tankCapacity: '',
      notes: '',
    });
    setCarModalVisible(true);
  };
 
  const openEditCar = (car) =&gt; {
    setEditingCarId(car.id);
    setCarForm({
      makeModel: car.makeModel || '',
      year: car.year || '',
      plate: car.plate || '',
      vin: car.vin || '',
      engine: car.engine || '',
      odometer: String(car.odometer || ''),
      tankCapacity: car.tankCapacity || '',
      notes: car.notes || '',
    });
    setCarModalVisible(true);
  };
 
  const saveCar = () =&gt; {
    if (!carForm.makeModel.trim()) {
      Alert.alert('Ошибка', 'Укажите марку и модель автомобиля');
      return;
    }
    const odoNum = parseInt(carForm.odometer, 10) || 0;
    if (editingCarId) {
      const updated = data.vehicles.map((v) =&gt;
        v.id === editingCarId
          ? { ...v, ...carForm, odometer: odoNum }
          : v
      );
      persistData({ ...data, vehicles: updated });
    } else {
      const newId = 'v_' + Date.now();
      const newVehicle = {
        id: newId,
        ...carForm,
        odometer: odoNum,
      };
      persistData({
        ...data,
        vehicles: [...data.vehicles, newVehicle],
        activeVehicleId: newId,
      });
    }
    setCarModalVisible(false);
  };
 
  const deleteCar = (carId) =&gt; {
    if (data.vehicles.length &lt;= 1) {
      Alert.alert('Невозможно удалить', 'В гараже должен оставаться хотя бы один автомобиль.');
      return;
    }
    Alert.alert('Удалить автомобиль?', 'Все записи ТО и регламенты этой машины также будут удалены.', [
      { text: 'Отмена', style: 'cancel' },
      {
        text: 'Удалить',
        style: 'destructive',
        onPress: () =&gt; {
          const remaining = data.vehicles.filter((v) =&gt; v.id !== carId);
          const nextActive = data.activeVehicleId === carId ? remaining[0].id : data.activeVehicleId;
          persistData({
            ...data,
            vehicles: remaining,
            activeVehicleId: nextActive,
            logs: data.logs.filter((l) =&gt; l.vehicleId !== carId),
            schedules: data.schedules.filter((s) =&gt; s.vehicleId !== carId),
          });
        },
      },
    ]);
  };
 
  const updateOdometer = () =&gt; {
    const val = parseInt(newOdoValue, 10);
    if (isNaN(val) || val &lt; 0) {
      Alert.alert('Ошибка', 'Введите корректный пробег');
      return;
    }
    const updated = data.vehicles.map((v) =&gt;
      v.id === activeCar.id ? { ...v, odometer: val } : v
    );
    persistData({ ...data, vehicles: updated });
    setOdoModalVisible(false);
  };
 
  // --- Действия с журналом ТО ---
  const openAddLog = () =&gt; {
    setLogForm({
      date: new Date().toISOString().slice(0, 10),
      mileage: String(activeCar?.odometer || ''),
      categoryId: 'engine',
      title: '',
      parts: '',
      tools: '',
      partsCost: '',
      laborCost: '',
      performer: 'diy',
      notes: '',
    });
    setLogModalVisible(true);
  };
 
  const saveLog = () =&gt; {
    if (!logForm.title.trim()) {
      Alert.alert('Ошибка', 'Укажите название выполненной работы');
      return;
    }
    const mileageNum = parseInt(logForm.mileage, 10) || activeCar.odometer || 0;
    const pCost = parseFloat(logForm.partsCost) || 0;
    const lCost = logForm.performer === 'diy' ? 0 : parseFloat(logForm.laborCost) || 0;
    const newEntry = {
      id: 'l_' + Date.now(),
      vehicleId: activeCar.id,
      date: logForm.date || new Date().toISOString().slice(0, 10),
      mileage: mileageNum,
      categoryId: logForm.categoryId,
      title: logForm.title.trim(),
      parts: logForm.parts.trim(),
      tools: logForm.tools.trim(),
      partsCost: pCost,
      laborCost: lCost,
      totalCost: pCost + lCost,
      performer: logForm.performer,
      notes: logForm.notes.trim(),
    };
    const updatedVehicles = data.vehicles.map((v) =&gt;
      v.id === activeCar.id &amp;&amp; mileageNum &gt; v.odometer
        ? { ...v, odometer: mileageNum }
        : v
    );
    persistData({
      ...data,
      vehicles: updatedVehicles,
      logs: [newEntry, ...data.logs],
    });
    setLogModalVisible(false);
  };
 
  // --- Действия с регламентом ---
  const openAddSchedule = () =&gt; {
    setScheduleForm({
      title: '',
      categoryId: 'engine',
      intervalKm: '5000',
      intervalMonths: '6',
      lastDoneKm: String(activeCar?.odometer || 0),
      lastDoneDate: new Date().toISOString().slice(0, 10),
    });
    setScheduleModalVisible(true);
  };
 
  const saveSchedule = () =&gt; {
    if (!scheduleForm.title.trim()) {
      Alert.alert('Ошибка', 'Укажите название регламентной работы');
      return;
    }
    const newItem = {
      id: 's_' + Date.now(),
      vehicleId: activeCar.id,
      title: scheduleForm.title.trim(),
      categoryId: scheduleForm.categoryId,
      intervalKm: parseInt(scheduleForm.intervalKm, 10) || 10000,
      intervalMonths: parseInt(scheduleForm.intervalMonths, 10) || 12,
      lastDoneKm: parseInt(scheduleForm.lastDoneKm, 10) || 0,
      lastDoneDate: scheduleForm.lastDoneDate || new Date().toISOString().slice(0, 10),
    };
    persistData({
      ...data,
      schedules: [...data.schedules, newItem],
    });
    setScheduleModalVisible(false);
  };
 
  const completeScheduleItem = (item) =&gt; {
    const currentKm = activeCar.odometer || 0;
    const today = new Date().toISOString().slice(0, 10);
    const updatedSchedules = data.schedules.map((s) =&gt;
      s.id === item.id ? { ...s, lastDoneKm:
