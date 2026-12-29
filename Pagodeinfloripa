import React, { useState, useEffect, useMemo, useRef } from 'react';
import {
  Calendar, MapPin, Users, Trophy, User, Search, Bell, Share2, Heart,
  MessageSquare, Plus, Check, X, Compass, Navigation, ExternalLink,
  Instagram, Music, Shield, Star, Filter, Clock, ChevronLeft, ChevronRight,
  Image as ImageIcon, Trash2, CheckCircle, AlertCircle, LogOut, LogIn,
  Menu, Sparkles, Megaphone, Send, Building2, Mic2, Map as MapIcon, List
} from 'lucide-react';
import { initializeApp } from 'firebase/app';
import {
  getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged,
  GoogleAuthProvider, signInWithPopup, signInWithEmailAndPassword,
  createUserWithEmailAndPassword, signOut, updateProfile
} from 'firebase/auth';
import {
  getFirestore, doc, setDoc, getDoc, updateDoc, deleteDoc,
  onSnapshot, collection, addDoc, arrayUnion, arrayRemove
} from 'firebase/firestore';

// --- INICIALIZAÇÃO FIREBASE ---
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'pagode-in-floripa-default';

// --- CONSTANTES E IDENTIDADE ---
const REGIOES = [
  'Floripa Central',
  'Floripa Norte',
  'Floripa Leste',
  'Floripa Sul',
  'Floripa Continente',
  'São José',
  'Palhoça',
  'Biguaçu'
];

const CATEGORIAS_FORUM = ['Rolês', 'Grupos', 'Casas', 'Música', 'Classificados', 'Off-topic'];

const CATEGORIAS_PREMIO = [
  { id: 'grupo', nome: 'Melhor Grupo', desc: 'O grupo que mais fez a galera cantar junto no ano.' },
  { id: 'audiovisual', nome: 'Audiovisual', desc: 'Melhor DVD, clipe ou live session da Grande Floripa.' },
  { id: 'autoral', nome: 'Música Autoral', desc: 'O hit autoral que não saiu da cabeça da ilha.' },
  { id: 'evento', nome: 'Melhor Evento', desc: 'O evento mais marcante da temporada.' },
  { id: 'show_nacional', nome: 'Show Nacional', desc: 'A melhor atração nacional que passou por aqui.' },
  { id: 'casa', nome: 'Melhor Casa', desc: 'Aquele bar ou casa com a melhor vibe e estrutura.' },
  { id: 'role_na_faixa', nome: 'Rolê na Faixa', desc: 'O melhor pagode gratuito da região.' }
];

// --- UTILITÁRIOS DE DATA ---
const getDateString = (daysOffset = 0) => {
  const d = new Date();
  d.setDate(d.getDate() + daysOffset);
  return d.toISOString().split('T')[0];
};

const formatDateBR = (dateStr) => {
  if (!dateStr) return '';
  const [y, m, d] = dateStr.split('-');
  return `${d}/${m}`;
};

const getDayLabel = (dateStr) => {
  const today = getDateString(0);
  const tomorrow = getDateString(1);
  if (dateStr === today) return 'HOJE';
  if (dateStr === tomorrow) return 'AMANHÃ';
  const d = new Date(dateStr + 'T12:00:00');
  const days = ['Dom', 'Seg', 'Ter', 'Qua', 'Qui', 'Sex', 'Sáb'];
  return `${days[d.getDay()]} • ${formatDateBR(dateStr)}`;
};

// Fórmula de Haversine para distância em KM
const calculateDistance = (lat1, lon1, lat2, lon2) => {
  if (!lat1 || !lon1 || !lat2 || !lon2) return null;
  const R = 6371;
  const dLat = ((lat2 - lat1) * Math.PI) / 180;
  const dLon = ((lon2 - lon1) * Math.PI) / 180;
  const a =
    Math.sin(dLat / 2) * Math.sin(dLat / 2) +
    Math.cos((lat1 * Math.PI) / 180) *
      Math.cos((lat2 * Math.PI) / 180) *
      Math.sin(dLon / 2) *
      Math.sin(dLon / 2);
  const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
  return +(R * c).toFixed(1);
};

// --- DADOS INICIAIS (SEED AUTOMÁTICO) ---
const SEED_VENUES = [
  { id: 'v1', name: 'Bar do Jefe', region: 'Floripa Central', address: 'Rua Tiradentes, 120 - Centro, Florianópolis', lat: -27.5969, lng: -48.5495, phone: '48999001122', instagram: '@bardojefe', desc: 'O point clássico do pagode e samba no coração da Ilha. Cerveja trincando e roda de samba toda semana.', hours: 'Ter a Dom • 17h às 02h', photo: 'https://images.unsplash.com/photo-1514525253161-7a46d19cd819?auto=format&fit=crop&w=800&q=80', followers: ['u_seed1'] },
  { id: 'v2', name: 'Alameda do Samba', region: 'Floripa Central', address: 'Av. Hercílio Luz, 450 - Centro, Florianópolis', lat: -27.5945, lng: -48.5460, phone: '48999112233', instagram: '@alamedadosamba', desc: 'Samba de raiz e pagode animado com estrutura coberta e energia lá em cima.', hours: 'Qui a Dom • 18h às 03h', photo: 'https://images.unsplash.com/photo-1470225620780-dba8ba36b745?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'v3', name: 'Amo Floripa', region: 'Floripa Leste', address: 'Av. das Rendeiras, 1020 - Lagoa da Conceição', lat: -27.6036, lng: -48.4631, phone: '48999223344', instagram: '@amofloripa', desc: 'Pôr do sol na Lagoa ao som do melhor pagode da ilha. Drinks exclusivos e público bonito.', hours: 'Sex a Dom • 16h às 02h', photo: 'https://images.unsplash.com/photo-1501386761578-eac5c94b800a?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'v4', name: 'Bugio Centro', region: 'Floripa Central', address: 'Rua Victor Meirelles, 112 - Centro', lat: -27.5978, lng: -48.5482, phone: '48999334455', instagram: '@bugiocentro', desc: 'Tradicional reduto do samba, chope artesanal e muita cultura manezinha.', hours: 'Ter a Sáb • 17h às 01h', photo: 'https://images.unsplash.com/photo-1516450360452-9312f5e86fc7?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'v5', name: 'Vilarejo Beach', region: 'Floripa Norte', address: 'Rod. Tertuliano Brito Xavier, 890 - Canasvieiras', lat: -27.4310, lng: -48.4615, phone: '48999445566', instagram: '@vilarejobeach', desc: 'Pé na areia no Norte da Ilha com pagode todo fim de semana e clima de verão o ano inteiro.', hours: 'Sex a Dom • 15h às 01h', photo: 'https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'v6', name: 'Feeling Lounge', region: 'São José', address: 'Av. Lédio João Martins, 500 - Kobrasol, São José', lat: -27.5931, lng: -48.6108, phone: '48999556677', instagram: '@feelinglounge', desc: 'A casa mais badalada de São José. Estrutura de balada com os maiores grupos da região.', hours: 'Qui a Dom • 20h às 04h', photo: 'https://images.unsplash.com/photo-1545128485-c400e7702796?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'v7', name: 'Floripa Mall', region: 'Floripa Norte', address: 'Rod. SC-401, 4150 - Saco Grande', lat: -27.5432, lng: -48.5015, phone: '48999667788', instagram: '@floripamall', desc: 'Happy hour diferenciado com música ao vivo e estacionamento fácil no Norte.', hours: 'Qui a Dom • 18h às 23h', photo: 'https://images.unsplash.com/photo-1492684223066-81342ee5ff30?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'v8', name: 'Bar do Boni', region: 'Floripa Sul', address: 'Av. Pequeno Príncipe, 2200 - Campeche', lat: -27.6765, lng: -48.4902, phone: '48999778899', instagram: '@bardoboni', desc: 'O clássico do Sul da Ilha! Roda de samba raiz, petiscos deliciosos e astral inigualável.', hours: 'Qua a Dom • 16h às 00h', photo: 'https://images.unsplash.com/photo-1511192336575-5a79af67a629?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'v9', name: 'Sunset Beira-mar', region: 'Floripa Continente', address: 'Av. Beira-Mar Continental, s/n - Estreito', lat: -27.5880, lng: -48.5790, phone: '48999889900', instagram: '@sunsetbeiramar', desc: 'A melhor vista da Ponte Hercílio Luz ao som do pagodinho mais gostoso do Continente.', hours: 'Sex a Dom • 16h às 01h', photo: 'https://images.unsplash.com/photo-1429962714451-bb934ecdc4ec?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'v10', name: 'Moá Lounge Bar', region: 'Palhoça', address: 'Rua Pref. Reinoldo Alves, 340 - Pagani, Palhoça', lat: -27.6435, lng: -48.6708, phone: '48999009988', instagram: '@moaloungebar', desc: 'Referência em pagode e drinks na Palhoça. Ambiente moderno e som de altíssima qualidade.', hours: 'Sex a Dom • 19h às 03h', photo: 'https://images.unsplash.com/photo-1574391884720-bbc3740c59d1?auto=format&fit=crop&w=800&q=80', followers: [] }
];

const SEED_GROUPS = [
  { id: 'g1', name: 'PDN (Pagode da Nação)', city: 'Florianópolis', instagram: '@pdnoficial', desc: 'O maior fenômeno do pagode da Grande Floripa. Repertório atual, energia surreal e muito swing.', members: 'Lucas, Matheus, Gui, Rafa', photo: 'https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'g2', name: 'Pagode 2R', city: 'São José', instagram: '@pagode2r', desc: 'Misturando os clássicos dos anos 90 com os sucessos atuais em uma roda de samba contagiante.', members: 'Rodrigo, Ricardo, Léo', photo: 'https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'g3', name: 'Som da Rua', city: 'Florianópolis', instagram: '@somdaruafloripa', desc: 'A batida da ilha! Muita percussão e resenha boa nos melhores bares de Floripa.', members: 'Bruno, Thiago, Vini', photo: 'https://images.unsplash.com/photo-1459749411175-04bf5292ceea?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'g4', name: 'Nosso Samba', city: 'Palhoça', instagram: '@nossosambasc', desc: 'Samba autêntico e pagode de mesa que conquista todos os públicos por onde passa.', members: 'Anderson, Felipe, Caio', photo: 'https://images.unsplash.com/photo-1508700115892-45ecd05ae2ad?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'g5', name: 'Por Acaso', city: 'Florianópolis', instagram: '@grupoporacaso', desc: 'Mais de uma década embalando os corações apaixonados de Santa Catarina.', members: 'Diego, Júnior, Pedro', photo: 'https://images.unsplash.com/photo-1465847899084-d164df4dedc6?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'g6', name: 'Em Cima da Hora', city: 'Biguaçu', instagram: '@emcimadahorasc', desc: 'Repertório versátil e animação garantida do primeiro ao último acorde.', members: 'Gabriel, Marcos, João', photo: 'https://images.unsplash.com/photo-1514320291840-2e0a9bf2a9ae?auto=format&fit=crop&w=800&q=80', followers: [] },
  { id: 'g7', name: 'Samba da Lapa', city: 'Florianópolis', instagram: '@sambadalapasc', desc: 'Resgatando a essência carioca e manezinha com muito cavaquinho e pandeiro.', members: 'Renan, Igor, Fábio', photo: 'https://images.unsplash.com/photo-1506157786151-b8491531f063?auto=format&fit=crop&w=800&q=80', followers: [] }
];

const SEED_EVENTS = [
  { id: 'e1', title: 'Samba de Segunda no Jefe', venueId: 'v1', venueName: 'Bar do Jefe', groupId: 'g1', groupName: 'PDN (Pagode da Nação)', region: 'Floripa Central', date: getDateString(0), time: '20:00', address: 'Rua Tiradentes, 120 - Centro', instagram: '@bardojefe', cover: 'https://images.unsplash.com/photo-1514525253161-7a46d19cd819?auto=format&fit=crop&w=800&q=80', status: 'approved', interested: ['u_a', 'u_b', 'u_c'] },
  { id: 'e2', title: 'Sunset da Lagoa com 2R', venueId: 'v3', venueName: 'Amo Floripa', groupId: 'g2', groupName: 'Pagode 2R', region: 'Floripa Leste', date: getDateString(0), time: '18:30', address: 'Av. das Rendeiras, 1020 - Lagoa', instagram: '@amofloripa', cover: 'https://images.unsplash.com/photo-1501386761578-eac5c94b800a?auto=format&fit=crop&w=800&q=80', status: 'approved', interested: ['u_a'] },
  { id: 'e3', title: 'Pagode no Kobrasol', venueId: 'v6', venueName: 'Feeling Lounge', groupId: 'g3', groupName: 'Som da Rua', region: 'São José', date: getDateString(0), time: '21:00', address: 'Av. Lédio João Martins, 500 - Kobrasol', instagram: '@feelinglounge', cover: 'https://images.unsplash.com/photo-1545128485-c400e7702796?auto=format&fit=crop&w=800&q=80', status: 'approved', interested: ['u_x', 'u_y'] },
  { id: 'e4', title: 'Roda de Samba da Ilha', venueId: 'v2', venueName: 'Alameda do Samba', groupId: 'g7', groupName: 'Samba da Lapa', region: 'Floripa Central', date: getDateString(1), time: '19:30', address: 'Av. Hercílio Luz, 450 - Centro', instagram: '@alamedadosamba', cover: 'https://images.unsplash.com/photo-1470225620780-dba8ba36b745?auto=format&fit=crop&w=800&q=80', status: 'approved', interested: [] },
  { id: 'e5', title: 'Quinta da Palhoça', venueId: 'v10', venueName: 'Moá Lounge Bar', groupId: 'g4', groupName: 'Nosso Samba', region: 'Palhoça', date: getDateString(2), time: '20:30', address: 'Rua Pref. Reinoldo Alves, 340 - Pagani', instagram: '@moaloungebar', cover: 'https://images.unsplash.com/photo-1574391884720-bbc3740c59d1?auto=format&fit=crop&w=800&q=80', status: 'approved', interested: [] },
  { id: 'e6', title: 'Pagodinho Pé na Areia', venueId: 'v5', venueName: 'Vilarejo Beach', groupId: 'g5', groupName: 'Por Acaso', region: 'Floripa Norte', date: getDateString(4), time: '16:00', address: 'Rod. Tertuliano Brito Xavier, 890 - Canasvieiras', instagram: '@vilarejobeach', cover: 'https://images.unsplash.com/photo-1533174072545-7a4b6ad7a6c3?auto=format&fit=crop&w=800&q=80', status: 'approved', interested: [] },
  { id: 'e7', title: 'Samba do Campeche', venueId: 'v8', venueName: 'Bar do Boni', groupId: 'g6', groupName: 'Em Cima da Hora', region: 'Floripa Sul', date: getDateString(5), time: '17:00', address: 'Av. Pequeno Príncipe, 2200 - Campeche', instagram: '@bardoboni', cover: 'https://images.unsplash.com/photo-1511192336575-5a79af67a629?auto=format&fit=crop&w=800&q=80', status: 'approved', interested: [] },
  { id: 'e8', title: 'Beira-Mar Sunset Pagode', venueId: 'v9', venueName: 'Sunset Beira-mar', groupId: 'g1', groupName: 'PDN (Pagode da Nação)', region: 'Floripa Continente', date: getDateString(5), time: '16:30', address: 'Av. Beira-Mar Continental - Estreito', instagram: '@sunsetbeiramar', cover: 'https://images.unsplash.com/photo-1429962714451-bb934ecdc4ec?auto=format&fit=crop&w=800&q=80', status: 'approved', interested: [] }
];

const SEED_POSTS = [
  { id: 'p1', category: 'Rolês', title: 'Qual o melhor pagode de sexta no Centro?', body: 'Galera, tô indo com uns amigos de fora passar o fim de semana em Floripa. Entre o Bar do Jefe e a Alameda do Samba, qual tá bombando mais na sexta?', authorName: 'Mariana Costa', authorId: 'seed_u1', photo: 'https://images.unsplash.com/photo-1516450360452-9312f5e86fc7?auto=format&fit=crop&w=800&q=80', likes: ['u1', 'u2'], comments: [{ id: 'c1', authorName: 'Pedro H.', text: 'Os dois são incríveis! O Jefe tem aquela energia mais raiz, vale chegar cedo.' }], createdAt: Date.now() - 3600000 },
  { id: 'p2', category: 'Grupos', title: 'Show absurdo do PDN ontem!', body: 'Que repertório foi aquele?! Do início ao fim todo mundo cantando alto. Quem mais tava lá?', authorName: 'Lucas Silva', authorId: 'seed_u2', photo: 'https://images.unsplash.com/photo-1492684223066-81342ee5ff30?auto=format&fit=crop&w=800&q=80', likes: ['u1', 'u2', 'u3', 'u4'], comments: [], createdAt: Date.now() - 86400000 }
];

const SEED_NOMINEES = {
  grupo: [
    { id: 'n_g1', name: 'PDN (Pagode da Nação)', votes: 142 },
    { id: 'n_g2', name: 'Pagode 2R', votes: 118 },
    { id: 'n_g3', name: 'Som da Rua', votes: 95 },
    { id: 'n_g4', name: 'Nosso Samba', votes: 84 }
  ],
  audiovisual: [
    { id: 'n_a1', name: 'DVD Ao Vivo na Ilha - PDN', votes: 110 },
    { id: 'n_a2', name: 'Sunset Session - Pagode 2R', votes: 98 },
    { id: 'n_a3', name: 'Samba da Lapa no Centro', votes: 76 }
  ],
  autoral: [
    { id: 'n_m1', name: 'Noite na Lagoa - Som da Rua', votes: 89 },
    { id: 'n_m2', name: 'Vem pra Ilha - Por Acaso', votes: 74 },
    { id: 'n_m3', name: 'Cerveja e Pandeiro - Nosso Samba', votes: 67 }
  ],
  evento: [
    { id: 'n_e1', name: 'Festival Pagode in Floripa', votes: 210 },
    { id: 'n_e2', name: 'Tardezinha do Jefe', votes: 156 },
    { id: 'n_e3', name: 'Sunset Lagoa Especial', votes: 130 }
  ],
  show_nacional: [
    { id: 'n_s1', name: 'Tardezinha (Thiaguinho)', votes: 245 },
    { id: 'n_s2', name: 'Menos é Mais', votes: 198 },
    { id: 'n_s3', name: 'Ferrugem', votes: 142 }
  ],
  casa: [
    { id: 'n_c1', name: 'Bar do Jefe', votes: 165 },
    { id: 'n_c2', name: 'Amo Floripa', votes: 140 },
    { id: 'n_c3', name: 'Alameda do Samba', votes: 122 },
    { id: 'n_c4', name: 'Feeling Lounge', votes: 105 }
  ],
  role_na_faixa: [
    { id: 'n_r1', name: 'Samba na Praça da Alfândega', votes: 132 },
    { id: 'n_r2', name: 'Roda da Lagoa Aberta', votes: 115 },
    { id: 'n_r3', name: 'Pagode no Parque de Coqueiros', votes: 88 }
  ]
};

// --- COMPONENTE PRINCIPAL ---
export default function App() {
  // Autenticação & Usuário
  const [user, setUser] = useState(null);
  const [userProfile, setUserProfile] = useState(null);
  const [authReady, setAuthReady] = useState(false);

  // Navegação & UI
  const [activeTab, setActiveTab] = useState('agenda'); // agenda, perto, comunidade, premio, perfil, anunciar, admin, spotify
  const [selectedRegion, setSelectedRegion] = useState('Todas');
  const [dateFilter, setDateFilter] = useState('hoje'); // hoje, amanha, fds, todos
  const [agendaView, setAgendaView] = useState('lista'); // lista, calendario
  const [searchQuery, setSearchQuery] = useState('');
  const [toast, setToast] = useState(null);

  // Dados Firestore
  const [venues, setVenues] = useState(SEED_VENUES);
  const [groups, setGroups] = useState(SEED_GROUPS);
  const [events, setEvents] = useState(SEED_EVENTS);
  const [posts, setPosts] = useState(SEED_POSTS);
  const [awardData, setAwardData] = useState(SEED_NOMINEES);
  const [userVotes, setUserVotes] = useState({});
  const [notifications, setNotifications] = useState([
    { id: 'n1', title: 'Bem-vindo ao Pagode in Floripa!', desc: 'Ative o GPS para descobrir o pagode mais perto de você.', read: false }
  ]);

  // Modais
  const [showAuthModal, setShowAuthModal] = useState(false);
  const [showCreateEventModal, setShowCreateEventModal] = useState(false);
  const [showCreatePostModal, setShowCreatePostModal] = useState(false);
  const [showNotifications, setShowNotifications] = useState(false);
  const [selectedEntity, setSelectedEntity] = useState(null); // { type: 'venue'|'group', data }

  // GPS
  const [userLocation, setUserLocation] = useState(null);
  const [gpsLoading, setGpsLoading] = useState(false);
  const [gpsError, setGpsError] = useState(null);

  // Fórum
  const [forumCategory, setForumCategory] = useState('Todas');
  const [commentInputs, setCommentInputs] = useState({});

  // Calendário
  const [calendarMonth, setCalendarMonth] = useState(new Date().getMonth());
  const [calendarYear, setCalendarYear] = useState(new Date().getFullYear());

  // Toast Helper (sem alert/confirm)
  const showToast = (msg, type = 'success') => {
    setToast({ msg, type });
    setTimeout(() => setToast(null), 3500);
  };

  // --- AUTENTICAÇÃO FIREBASE (REGRA 3) ---
  useEffect(() => {
    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.warn('Auth init warning:', err);
      }
    };
    initAuth();
    const unsub = onAuthStateChanged(auth, (currentUser) => {
      setUser(currentUser);
      setAuthReady(true);
    });
    return () => unsub();
  }, []);

  // --- CARREGAMENTO EM TEMPO REAL FIRESTORE ---
  useEffect(() => {
    if (!user) return;

    const eventsRef = collection(db, 'artifacts', appId, 'public', 'data', 'events');
    const venuesRef = collection(db, 'artifacts', appId, 'public', 'data', 'venues');
    const groupsRef = collection(db, 'artifacts', appId, 'public', 'data', 'groups');
    const postsRef = collection(db, 'artifacts', appId, 'public', 'data', 'posts');

    const unsubEvents = onSnapshot(eventsRef, (snap) => {
      if (!snap.empty) {
        setEvents(snap.docs.map(d => ({ id: d.id, ...d.data() })));
      }
    }, (err) => console.warn('Events snapshot err:', err));

    const unsubVenues = onSnapshot(venuesRef, (snap) => {
      if (!snap.empty) {
        setVenues(snap.docs.map(d => ({ id: d.id, ...d.data() })));
      }
    }, (err) => console.warn('Venues snapshot err:', err));

    const unsubGroups = onSnapshot(groupsRef, (snap) => {
      if (!snap.empty) {
        setGroups(snap.docs.map(d => ({ id: d.id, ...d.data() })));
      }
    }, (err) => console.warn('Groups snapshot err:', err));

    const unsubPosts = onSnapshot(postsRef, (snap) => {
      if (!snap.empty) {
        const loaded = snap.docs.map(d => ({ id: d.id, ...d.data() }));
        loaded.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
        setPosts(loaded);
      }
    }, (err) => console.warn('Posts snapshot err:', err));

    // Perfil do usuário
    const profileRef = doc(db, 'artifacts', appId, 'users', user.uid, 'profile', 'info');
    getDoc(profileRef).then((snap) => {
      if (snap.exists()) {
        setUserProfile(snap.data());
      } else {
        setUserProfile({
          name: user.displayName || 'Fã do Pagode',
          email: user.email || '',
          type: 'user', // user, venue, group, admin
          city: 'Florianópolis',
          photo: user.photoURL || ''
        });
      }
    }).catch(() => {});

    // Votos do usuário
    const votesRef = doc(db, 'artifacts', appId, 'users', user.uid, 'awards', 'votes');
    getDoc(votesRef).then((snap) => {
      if (snap.exists()) setUserVotes(snap.data());
    }).catch(() => {});

    return () => {
      unsubEvents();
      unsubVenues();
      unsubGroups();
      unsubPosts();
    };
  }, [user]);

  // --- FUNÇÕES DE INTERAÇÃO ---
  const handleToggleInterested = async (event) => {
    if (!user) return setShowAuthModal(true);
    const isInterested = (event.interested || []).includes(user.uid);
    const updated = isInterested
      ? (event.interested || []).filter(id => id !== user.uid)
      : [...(event.interested || []), user.uid];

    setEvents(prev => prev.map(e => e.id === event.id ? { ...e, interested: updated } : e));
    try {
      await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'events', event.id), {
        ...event, interested: updated
      }, { merge: true });
      showToast(isInterested ? 'Removido da sua lista.' : 'Você confirmou: Quero ir! 🎉');
    } catch {
      showToast('Salvo localmente!');
    }
  };

  const handleShare = (title, text) => {
    if (navigator.share) {
      navigator.share({ title, text, url: window.location.href }).catch(() => {});
    } else {
      navigator.clipboard?.writeText(`${title} - ${text}`).catch(() => {});
      showToast('Link copiado para compartilhar!');
    }
  };

  const handleVote = async (categoryId, nomineeId) => {
    if (!user) return setShowAuthModal(true);
    if (userVotes[categoryId]) {
      return showToast('Você já votou nesta categoria!', 'info');
    }
    const newVotes = { ...userVotes, [categoryId]: nomineeId };
    setUserVotes(newVotes);

    setAwardData(prev => ({
      ...prev,
      [categoryId]: prev[categoryId].map(n => n.id === nomineeId ? { ...n, votes: n.votes + 1 } : n)
    }));

    try {
      await setDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'awards', 'votes'), newVotes);
    } catch {}
    showToast('Voto registrado com sucesso! 🏆');
  };

  const handleRequestGPS = () => {
    setGpsLoading(true);
    setGpsError(null);
    if (!navigator.geolocation) {
      setGpsError('Geolocalização não suportada no seu navegador.');
      setUserLocation({ lat: -27.5969, lng: -48.5495, isFallback: true });
      setGpsLoading(false);
      return;
    }
    navigator.geolocation.getCurrentPosition(
      (pos) => {
        setUserLocation({ lat: pos.coords.latitude, lng: pos.coords.longitude, isFallback: false });
        setGpsLoading(false);
        showToast('Localização atualizada! Mostrando os mais próximos.');
      },
      () => {
        setGpsError('Permissão negada. Usando Centro de Florianópolis como referência.');
        setUserLocation({ lat: -27.5969, lng: -48.5495, isFallback: true });
        setGpsLoading(false);
      },
      { timeout: 8000 }
    );
  };

  const handleToggleFollow = (type, entity) => {
    if (!user) return setShowAuthModal(true);
    const uid = user.uid;
    const isFollowing = (entity.followers || []).includes(uid);
    const newFollowers = isFollowing
      ? (entity.followers || []).filter(id => id !== uid)
      : [...(entity.followers || []), uid];

    if (type === 'venue') {
      setVenues(prev => prev.map(v => v.id === entity.id ? { ...v, followers: newFollowers } : v));
    } else {
      setGroups(prev => prev.map(g => g.id === entity.id ? { ...g, followers: newFollowers } : g));
    }
    setSelectedEntity(prev => prev ? { ...prev, data: { ...prev.data, followers: newFollowers } } : null);
    showToast(isFollowing ? `Deixou de seguir ${entity.name}` : `Seguindo ${entity.name}! 🔔`);
  };

  const handleLikePost = (postId) => {
    if (!user) return setShowAuthModal(true);
    setPosts(prev => prev.map(p => {
      if (p.id !== postId) return p;
      const likes = p.likes || [];
      const hasLiked = likes.includes(user.uid);
      return { ...p, likes: hasLiked ? likes.filter(id => id !== user.uid) : [...likes, user.uid] };
    }));
  };

  const handleAddComment = (postId) => {
    const text = (commentInputs[postId] || '').trim();
    if (!text) return;
    const authorName = userProfile?.name || 'Fã do Pagode';
    setPosts(prev => prev.map(p => {
      if (p.id !== postId) return p;
      return {
        ...p,
        comments: [...(p.comments || []), { id: 'c_' + Date.now(), authorName, text }]
      };
    }));
    setCommentInputs(prev => ({ ...prev, [postId]: '' }));
    showToast('Comentário adicionado!');
  };

  const handleApproveEvent = (eventId) => {
    setEvents(prev => prev.map(e => e.id === eventId ? { ...e, status: 'approved' } : e));
    showToast('Evento aprovado e publicado na agenda!');
  };

  const handleDeleteEvent = (eventId) => {
    setEvents(prev => prev.filter(e => e.id !== eventId));
    showToast('Evento removido.');
  };

  // --- FILTROS DE EVENTOS ---
  const filteredEvents = useMemo(() => {
    const today = getDateString(0);
    const tomorrow = getDateString(1);
    return events.filter(ev => {
      if (ev.status === 'pending' && activeTab !== 'admin') return false;
      if (selectedRegion !== 'Todas' && ev.region !== selectedRegion) return false;
      if (dateFilter === 'hoje' && ev.date !== today) return false;
      if (dateFilter === 'amanha' && ev.date !== tomorrow) return false;
      if (dateFilter === 'fds') {
        const d = new Date(ev.date + 'T12:00:00').getDay();
        if (d !== 5 && d !== 6 && d !== 0) return false;
      }
      if (searchQuery.trim()) {
        const q = searchQuery.toLowerCase();
        return (
          ev.title?.toLowerCase().includes(q) ||
          ev.venueName?.toLowerCase().includes(q) ||
          ev.groupName?.toLowerCase().includes(q) ||
          ev.region?.toLowerCase().includes(q)
        );
      }
      return true;
    });
  }, [events, selectedRegion, dateFilter, searchQuery, activeTab]);

  // Agrupamento por região (formato Instagram @pagodeinfloripa)
  const eventsByRegion = useMemo(() => {
    const grouped = {};
    filteredEvents.forEach(ev => {
      if (!grouped[ev.region]) grouped[ev.region] = [];
      grouped[ev.region].push(ev);
    });
    return grouped;
  }, [filteredEvents]);

  // Casas ordenadas por proximidade
  const venuesWithDistance = useMemo(() => {
    if (!userLocation) return venues.map(v => ({ ...v, distance: null }));
    return venues
      .map(v => ({ ...v, distance: calculateDistance(userLocation.lat, userLocation.lng, v.lat, v.lng) }))
      .sort((a, b) => (a.distance ?? 999) - (b.distance ?? 999));
  }, [venues, userLocation]);

  // --- SUB-COMPONENTES DE MODAIS ---
  const AuthModal = () => {
    const [mode, setMode] = useState('login');
    const [email, setEmail] = useState('');
    const [password, setPassword] = useState('');
    const [name, setName] = useState('');
    const [accountType, setAccountType] = useState('user');
    const [loading, setLoading] = useState(false);

    const handleSubmit = async (e) => {
      e.preventDefault();
      setLoading(true);
      try {
        if (mode === 'login') {
          await signInWithEmailAndPassword(auth, email, password);
          showToast('Login realizado com sucesso!');
        } else {
          const cred = await createUserWithEmailAndPassword(auth, email, password);
          await updateProfile(cred.user, { displayName: name });
          const profile = { name, email, type: accountType, city: 'Florianópolis' };
          setUserProfile(profile);
          await setDoc(doc(db, 'artifacts', appId, 'users', cred.user.uid, 'profile', 'info'), profile);
          showToast('Conta criada! Bem-vindo ao Pagode in Floripa.');
        }
        setShowAuthModal(false);
      } catch (err) {
        showToast('Erro na autenticação. Verifique seus dados.', 'error');
      } finally {
        setLoading(false);
      }
    };

    const handleGoogle = async () => {
      try {
        await signInWithPopup(auth, new GoogleAuthProvider());
        showToast('Conectado com Google!');
        setShowAuthModal(false);
      } catch {
        showToast('Login com Google indisponível neste modo.', 'info');
      }
    };

    return (
      <div className="fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div className="bg-[#2C0556] border border-[#D4F64B]/40 rounded-2xl w-full max-w-md p-6 text-white shadow-2xl relative">
          <button onClick={() => setShowAuthModal(false)} className="absolute top-4 right-4 text-white/70 hover:text-white">
            <X className="w-6 h-6" />
          </button>
          <div className="text-center mb-6">
            <h2 className="text-2xl font-extrabold text-[#D4F64B]">
              {mode === 'login' ? 'Entrar no Pagode in Floripa' : 'Criar minha conta'}
            </h2>
            <p className="text-sm text-purple-200 mt-1">Vote no prêmio, confirme presença e participe da comunidade.</p>
          </div>
          <form onSubmit={handleSubmit} className="space-y-4">
            {mode === 'register' && (
              <>
                <input
                  type="text" required placeholder="Nome completo (ou da Casa/Grupo)"
                  value={name} onChange={e => setName(e.target.value)}
                  className="w-full px-4 py-3 rounded-xl bg-white/10 border border-white/20 text-white placeholder-purple-300 focus:outline-none focus:border-[#D4F64B]"
                />
                <div className="grid grid-cols-3 gap-2">
                  {[
                    { id: 'user', label: 'Baladeiro' },
                    { id: 'venue', label: 'Casa/Bar' },
                    { id: 'group', label: 'Grupo' }
                  ].map(t => (
                    <button
                      key={t.id} type="button" onClick={() => setAccountType(t.id)}
                      className={`py-2 px-2 rounded-xl text-xs font-bold border transition ${accountType === t.id ? 'bg-[#D4F64B] text-[#2C0556] border-[#D4F64B]' : 'border-white/20 text-white/80'}`}
                    >
                      {t.label}
                    </button>
                  ))}
                </div>
              </>
            )}
            <input
              type="email" required placeholder="Seu e-mail"
              value={email} onChange={e => setEmail(e.target.value)}
              className="w-full px-4 py-3 rounded-xl bg-white/10 border border-white/20 text-white placeholder-purple-300 focus:outline-none focus:border-[#D4F64B]"
            />
            <input
              type="password" required placeholder="Sua senha"
              value={password} onChange={e => setPassword(e.target.value)}
              className="w-full px-4 py-3 rounded-xl bg-white/10 border border-white/20 text-white placeholder-purple-300 focus:outline-none focus:border-[#D4F64B]"
            />
            <button
              type="submit" disabled={loading}
              className="w-full py-3 rounded-xl bg-[#D4F64B] text-[#2C0556] font-extrabold hover:brightness-110 transition"
            >
              {loading ? 'Carregando...' : mode === 'login' ? 'Entrar' : 'Cadastrar'}
            </button>
          </form>
          <button
            onClick={handleGoogle}
            className="w-full mt-3 py-3 rounded-xl bg-white text-[#2C0556] font-bold flex items-center justify-center gap-2 hover:bg-gray-100 transition"
          >
            <LogIn className="w-4 h-4" /> Continuar com Google
          </button>
          <p className="text-center text-sm text-purple-200 mt-4">
            {mode === 'login' ? 'Ainda não tem conta?' : 'Já possui conta?'}{' '}
            <button onClick={() => setMode(mode === 'login' ? 'register' : 'login')} className="text-[#D4F64B] font-bold underline">
              {mode === 'login' ? 'Cadastre-se' : 'Faça login'}
            </button>
          </p>
        </div>
      </div>
    );
  };

  const CreateEventModal = () => {
    const [form, setForm] = useState({
      title: '', venueName: venues[0]?.name || '', groupName: groups[0]?.name || '',
      region: 'Floripa Central', date: getDateString(0), time: '20:00',
      address: '', instagram: '@pagodeinfloripa'
    });

    const handleCreate = async (e) => {
      e.preventDefault();
      const newEv = {
        id: 'ev_' + Date.now(),
        ...form,
        cover: 'https://images.unsplash.com/photo-1514525253161-7a46d19cd819?auto=format&fit=crop&w=800&q=80',
        status: 'pending',
        interested: []
      };
      setEvents(prev => [newEv, ...prev]);
      try {
        await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'events', newEv.id), newEv);
      } catch {}
      setShowCreateEventModal(false);
      showToast('Evento enviado para aprovação do administrador!');
    };

    return (
      <div className="fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div className="bg-[#2C0556] border border-[#D4F64B]/40 rounded-2xl w-full max-w-lg p-6 text-white shadow-2xl max-h-[90vh] overflow-y-auto">
          <div className="flex justify-between items-center mb-4">
            <h3 className="text-xl font-extrabold text-[#D4F64B]">Cadastrar Novo Evento</h3>
            <button onClick={() => setShowCreateEventModal(false)}><X className="w-6 h-6" /></button>
          </div>
          <form onSubmit={handleCreate} className="space-y-3">
            <input required placeholder="Nome do evento" value={form.title} onChange={e => setForm({ ...form, title: e.target.value })} className="w-full px-4 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white" />
            <div className="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <input required placeholder="Casa / Bar" value={form.venueName} onChange={e => setForm({ ...form, venueName: e.target.value })} className="w-full px-4 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white" />
              <input required placeholder="Grupo / Artista" value={form.groupName} onChange={e => setForm({ ...form, groupName: e.target.value })} className="w-full px-4 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white" />
            </div>
            <div className="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <select value={form.region} onChange={e => setForm({ ...form, region: e.target.value })} className="px-3 py-2.5 rounded-xl bg-[#1F033D] border border-white/20 text-white">
                {REGIOES.map(r => <option key={r} value={r}>{r}</option>)}
              </select>
              <input type="date" required value={form.date} onChange={e => setForm({ ...form, date: e.target.value })} className="px-3 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white" />
              <input type="time" required value={form.time} onChange={e => setForm({ ...form, time: e.target.value })} className="px-3 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white" />
            </div>
            <input required placeholder="Endereço completo" value={form.address} onChange={e => setForm({ ...form, address: e.target.value })} className="w-full px-4 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white" />
            <input placeholder="Instagram (ex: @bardojefe)" value={form.instagram} onChange={e => setForm({ ...form, instagram: e.target.value })} className="w-full px-4 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white" />
            <p className="text-xs text-purple-200">* Novos eventos ficam com status <b>pendente</b> até a aprovação no Painel Admin.</p>
            <button type="submit" className="w-full py-3 rounded-xl bg-[#D4F64B] text-[#2C0556] font-extrabold">Enviar para Aprovação</button>
          </form>
        </div>
      </div>
    );
  };

  const CreatePostModal = () => {
    const [title, setTitle] = useState('');
    const [body, setBody] = useState('');
    const [category, setCategory] = useState('Rolês');
    const [photoPreview, setPhotoPreview] = useState('');

    const handleFile = (e) => {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => setPhotoPreview(reader.result);
      reader.readAsDataURL(file);
    };

    const handlePublish = (e) => {
      e.preventDefault();
      const newPost = {
        id: 'p_' + Date.now(),
        category, title, body,
        authorName: userProfile?.name || 'Fã do Pagode',
        authorId: user?.uid || 'anon',
        photo: photoPreview || '',
        likes: [], comments: [],
        createdAt: Date.now()
      };
      setPosts(prev => [newPost, ...prev]);
      setShowCreatePostModal(false);
      showToast('Tópico publicado na comunidade!');
    };

    return (
      <div className="fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div className="bg-[#2C0556] border border-[#D4F64B]/40 rounded-2xl w-full max-w-lg p-6 text-white shadow-2xl">
          <div className="flex justify-between items-center mb-4">
            <h3 className="text-xl font-extrabold text-[#D4F64B]">Novo Tópico / Foto do Rolê</h3>
            <button onClick={() => setShowCreatePostModal(false)}><X className="w-6 h-6" /></button>
          </div>
          <form onSubmit={handlePublish} className="space-y-3">
            <select value={category} onChange={e => setCategory(e.target.value)} className="w-full px-4 py-2.5 rounded-xl bg-[#1F033D] border border-white/20 text-white">
              {CATEGORIAS_FORUM.map(c => <option key={c} value={c}>{c}</option>)}
            </select>
            <input required placeholder="Título da discussão" value={title} onChange={e => setTitle(e.target.value)} className="w-full px-4 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white" />
            <textarea required rows={3} placeholder="Compartilhe uma dica, foto ou resenha do pagode..." value={body} onChange={e => setBody(e.target.value)} className="w-full px-4 py-2.5 rounded-xl bg-white/10 border border-white/20 text-white" />
            <label className="flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white/10 border border-dashed border-[#D4F64B]/50 cursor-pointer text-sm text-[#D4F64B]">
              <ImageIcon className="w-4 h-4" /> Adicionar foto do rolê
              <input type="file" accept="image/*" onChange={handleFile} className="hidden" />
            </label>
            {photoPreview && (
              <img src={photoPreview} alt="Preview" className="w-full h-40 object-cover rounded-xl" />
            )}
            <button type="submit" className="w-full py-3 rounded-xl bg-[#D4F64B] text-[#2C0556] font-extrabold">Publicar na Comunidade</button>
          </form>
        </div>
      </div>
    );
  };

  // --- RENDERIZAÇÃO PRINCIPAL ---
  return (
    <div className="min-h-screen bg-[#2C0556] text-white font-sans pb-24 md:pb-8">
      {/* TOAST */}
      {toast && (
        <div className="fixed top-20 right-4 z-50 bg-[#D4F64B] text-[#2C0556] px-4 py-3 rounded-xl font-bold shadow-xl flex items-center gap-2 animate-bounce">
          <Sparkles className="w-4 h-4" /> {toast.msg}
        </div>
      )}

      {/* HEADER DESKTOP & MOBILE */}
      <header className="sticky top-0 z-40 bg-[#2C0556]/95 backdrop-blur-md border-b border-white/10">
        <div className="max-w-7xl mx-auto px-4 h-16 flex items-center justify-between gap-4">
          <button onClick={() => setActiveTab('agenda')} className="flex items-center gap-2.5">
            <div className="w-10 h-10 rounded-xl bg-[#D4F64B] text-[#2C0556] flex items-center justify-center font-black text-lg shadow-lg shadow-[#D4F64B]/20">
              PF
            </div>
            <div className="text-left leading-tight">
              <div className="font-black text-lg tracking-tight text-white">
                PAGODE <span className="text-[#D4F64B]">IN</span> FLORIPA
              </div>
              <div className="text-[10px] uppercase tracking-widest text-purple-300 font-semibold">
                Agenda & Comunidade Oficial
              </div>
            </div>
          </button>

          {/* Menu Desktop */}
          <nav className="hidden lg:flex items-center gap-1">
            {[
              { id: 'agenda', label: 'Agenda', icon: Calendar },
              { id: 'perto', label: 'Perto de Mim', icon: Compass },
              { id: 'comunidade', label: 'Comunidade', icon: MessageSquare },
              { id: 'premio', label: 'Prêmio Destaques', icon: Trophy },
              { id: 'spotify', label: 'Playlist', icon: Music },
              { id: 'anunciar', label: 'Anuncie Aqui', icon: Megaphone },
              { id: 'admin', label: 'Admin', icon: Shield }
            ].map(item => (
              <button
                key={item.id}
                onClick={() => setActiveTab(item.id)}
                className={`px-3 py-2 rounded-xl text-sm font-bold flex items-center gap-1.5 transition ${
                  activeTab === item.id
                    ? 'bg-[#D4F64B] text-[#2C0556]'
                    : 'text-purple-100 hover:bg-white/10'
                }`}
              >
                <item.icon className="w-4 h-4" /> {item.label}
              </button>
            ))}
          </nav>

          {/* Ações Direita */}
          <div className="flex items-center gap-2">
            <button
              onClick={() => setShowNotifications(!showNotifications)}
              className="relative p-2.5 rounded-xl bg-white/10 hover:bg-white/20 transition"
              title="Notificações"
            >
              <Bell className="w-5 h-5" />
              <span className="absolute top-1.5 right-1.5 w-2 h-2 rounded-full bg-[#D4F64B]" />
            </button>
            <button
              onClick={() => user && !user.isAnonymous ? setActiveTab('perfil') : setShowAuthModal(true)}
              className="px-3.5 py-2 rounded-xl bg-[#D4F64B] text-[#2C0556] font-extrabold text-sm flex items-center gap-1.5 hover:brightness-110 transition"
            >
              <User className="w-4 h-4" />
              <span className="hidden sm:inline">{user && !user.isAnonymous ? (userProfile?.name || 'Perfil') : 'Entrar'}</span>
            </button>
          </div>
        </div>

        {/* Dropdown Notificações */}
        {showNotifications && (
          <div className="absolute right-4 top-16 w-80 bg-[#1F033D] border border-[#D4F64B]/30 rounded-2xl shadow-2xl p-4 z-50">
            <div className="flex justify-between items-center mb-3">
              <span className="font-bold text-[#D4F64B]">Notificações</span>
              <button onClick={() => setShowNotifications(false)}><X className="w-4 h-4" /></button>
            </div>
            <div className="space-y-2">
              {notifications.map(n => (
                <div key={n.id} className="p-3 rounded-xl bg-white/5 border border-white/10 text-xs">
                  <div className="font-bold text-white">{n.title}</div>
                  <div className="text-purple-200 mt-0.5">{n.desc}</div>
                </div>
              ))}
            </div>
          </div>
        )}
      </header>

      {/* CONTEÚDO PRINCIPAL */}
      <main className="max-w-7xl mx-auto px-4 pt-6">
        {/* === ABA 1: AGENDA === */}
        {activeTab === 'agenda' && (
          <div className="space-y-6">
            {/* Hero Banner */}
            <div className="rounded-3xl bg-gradient-to-r from-[#3D0975] via-[#2C0556] to-[#1D023B] border border-[#D4F64B]/30 p-6 md:p-8 flex flex-col md:flex-row items-start md:items-center justify-between gap-6 shadow-2xl">
              <div>
                <span className="inline-block px-3 py-1 rounded-full bg-[#D4F64B]/15 border border-[#D4F64B]/40 text-[#D4F64B] text-xs font-extrabold uppercase tracking-wider mb-3">
                  Grande Florianópolis • SC
                </span>
                <h1 className="text-3xl md:text-4xl font-black leading-tight">
                  Onde tem <span className="text-[#D4F64B]">Pagode</span> hoje?
                </h1>
                <p className="text-purple-200 mt-2 max-w-xl text-sm md:text-base">
                  A agenda oficial da Ilha e do Continente separada por região, igual ao @pagodeinfloripa.
                </p>
              </div>
              <div className="flex flex-wrap gap-3">
                <button
                  onClick={() => { setActiveTab('perto'); handleRequestGPS(); }}
                  className="px-5 py-3 rounded-2xl bg-[#D4F64B] text-[#2C0556] font-extrabold flex items-center gap-2 shadow-lg hover:brightness-110 transition"
                >
                  <Compass className="w-5 h-5" /> Pagode perto de mim
                </button>
                <button
                  onClick={() => setShowCreateEventModal(true)}
                  className="px-5 py-3 rounded-2xl bg-white/10 border border-white/20 text-white font-bold flex items-center gap-2 hover:bg-white/20 transition"
                >
                  <Plus className="w-5 h-5" /> Divulgar Evento
                </button>
              </div>
            </div>

            {/* Barra de Busca e Filtros */}
            <div className="bg-white/5 border border-white/10 rounded-2xl p-4 space-y-4">
              <div className="flex flex-col md:flex-row gap-3">
                <div className="relative flex-1">
                  <Search className="w-5 h-5 text-purple-300 absolute left-3.5 top-1/2 -translate-y-1/2" />
                  <input
                    type="text"
                    placeholder="Buscar casa, grupo, evento ou região..."
                    value={searchQuery}
                    onChange={e => setSearchQuery(e.target.value)}
                    className="w-full pl-11 pr-4 py-2.5 rounded-xl bg-white/10 border border-white/15 text-white placeholder-purple-300 focus:outline-none focus:border-[#D4F64B]"
                  />
                </div>
                <div className="flex gap-2">
                  <button
                    onClick={() => setAgendaView('lista')}
                    className={`px-4 py-2.5 rounded-xl text-sm font-bold flex items-center gap-1.5 ${agendaView === 'lista' ? 'bg-[#D4F64B] text-[#2C0556]' : 'bg-white/10 text-white'}`}
                  >
                    <List className="w-4 h-4" /> Lista
                  </button>
                  <button
                    onClick={() => setAgendaView('calendario')}
                    className={`px-4 py-2.5 rounded-xl text-sm font-bold flex items-center gap-1.5 ${agendaView === 'calendario' ? 'bg-[#D4F64B] text-[#2C0556]' : 'bg-white/10 text-white'}`}
                  >
                    <Calendar className="w-4 h-4" /> Calendário
                  </button>
                </div>
              </div>

              {/* Filtro de Data */}
              <div className="flex flex-wrap gap-2">
                {[
                  { id: 'hoje', label: 'Hoje' },
                  { id: 'amanha', label: 'Amanhã' },
                  { id: 'fds', label: 'Fim de semana' },
                  { id: 'todos', label: 'Todos os dias' }
                ].map(d => (
                  <button
                    key={d.id}
                    onClick={() => setDateFilter(d.id)}
                    className={`px-4 py-1.5 rounded-full text-xs font-extrabold transition ${
                      dateFilter === d.id
                        ? 'bg-[#D4F64B] text-[#2C0556]'
                        : 'bg-white/10 text-purple-100 hover:bg-white/20'
                    }`}
                  >
                    {d.label}
                  </button>
                ))}
              </div>

              {/* Filtro de Região */}
              <div className="flex gap-2 overflow-x-auto pb-1 scrollbar-hide">
                <button
                  onClick={() => setSelectedRegion('Todas')}
                  className={`shrink-0 px-3.5 py-1.5 rounded-full text-xs font-bold border ${
                    selectedRegion === 'Todas' ? 'bg-white text-[#2C0556] border-white' : 'border-white/20 text-purple-200'
                  }`}
                >
                  Todas as regiões
                </button>
                {REGIOES.map(reg => (
                  <button
                    key={reg}
                    onClick={() => setSelectedRegion(reg)}
                    className={`shrink-0 px-3.5 py-1.5 rounded-full text-xs font-bold border transition ${
                      selectedRegion === reg
                        ? 'bg-white text-[#2C0556] border-white'
                        : 'border-white/20 text-purple-200 hover:border-[#D4F64B]/60'
                    }`}
                  >
                    {reg}
                  </button>
                ))}
              </div>
            </div>

            {/* VISUALIZAÇÃO EM LISTA AGRUPADA POR REGIÃO */}
            {agendaView === 'lista' ? (
              <div className="space-y-8">
                {Object.keys(eventsByRegion).length === 0 ? (
                  <div className="text-center py-12 bg-white/5 rounded-2xl border border-white/10">
                    <Calendar className="w-12 h-12 text-[#D4F64B] mx-auto mb-3 opacity-80" />
                    <p className="font-bold text-lg">Nenhum evento encontrado para este filtro.</p>
                    <button onClick={() => { setDateFilter('todos'); setSelectedRegion('Todas'); setSearchQuery(''); }} className="mt-3 text-[#D4F64B] underline font-bold text-sm">
                      Ver todos os eventos
                    </button>
                  </div>
                ) : (
                  Object.entries(eventsByRegion).map(([regiao, lista]) => (
                    <section key={regiao} className="space-y-4">
                      <div className="flex items-center gap-3">
                        <div className="h-6 w-1.5 rounded-full bg-[#D4F64B]" />
                        <h2 className="text-xl font-black tracking-wide uppercase text-white">
                          {regiao}
                        </h2>
                        <span className="text-xs font-bold px-2.5 py-0.5 rounded-full bg-white/10 text-[#D4F64B]">
                          {lista.length}
                        </span>
                      </div>

                      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
                        {lista.map(ev => {
                          const isInterested = (ev.interested || []).includes(user?.uid);
                          return (
                            <div key={ev.id} className="bg-white text-[#2C0556] rounded-3xl overflow-hidden shadow-xl border border-white/20 flex flex-col">
                              <div className="relative h-44">
                                <img src={ev.cover} alt={ev.title} className="w-full h-full object-cover" />
                                <div className="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-transparent" />
                                <span className="absolute top-3 left-3 px-3 py-1 rounded-full bg-[#D4F64B] text-[#2C0556] font-black text-xs shadow">
                                  {getDayLabel(ev.date)} • {ev.time}
                                </span>
                                <span className="absolute bottom-3 left-3 right-3 text-white font-black text-lg leading-tight drop-shadow">
                                  {ev.title}
                                </span>
                              </div>
                              <div className="p-4 flex-1 flex flex-col justify-between space-y-3">
                                <div className="space-y-1.5 text-sm">
                                  <div className="flex items-center gap-2 font-bold text-[#2C0556]">
                                    <Building2 className="w-4 h-4 text-purple-700 shrink-0" /> {ev.venueName}
                                  </div>
                                  <div className="flex items-center gap-2 font-semibold text-purple-800">
                                    <Mic2 className="w-4 h-4 text-purple-700 shrink-0" /> {ev.groupName}
                                  </div>
                                  <div className="flex items-center gap-2 text-xs text-gray-600">
                                    <MapPin className="w-3.5 h-3.5 shrink-0" /> {ev.address}
                                  </div>
                                </div>
                                <div className="flex items-center gap-2 pt-2 border-t border-gray-100">
                                  <button
                                    onClick={() => handleToggleInterested(ev)}
                                    className={`flex-1 py-2.5 rounded-xl font-extrabold text-xs flex items-center justify-center gap-1.5 transition ${
                                      isInterested
                                        ? 'bg-[#2C0556] text-[#D4F64B]'
                                        : 'bg-[#D4F64B] text-[#2C0556] hover:brightness-95'
                                    }`}
                                  >
                                    <Check className="w-4 h-4" />
                                    {isInterested ? 'Confirmado' : 'Quero ir'} ({(ev.interested || []).length})
                                  </button>
                                  <button
                                    onClick={() => handleShare(ev.title, `${ev.venueName} - ${ev.groupName} (${formatDateBR(ev.date)} às ${ev.time})`)}
                                    className="p-2.5 rounded-xl bg-gray-100 text-[#2C0556] hover:bg-gray-200 transition"
                                    title="Compartilhar"
                                  >
                                    <Share2 className="w-4 h-4" />
                                  </button>
                                </div>
                              </div>
                            </div>
                          );
                        })}
                      </div>
                    </section>
                  ))
                )}
              </div>
            ) : (
              /* CALENDÁRIO MENSAL */
              <div className="bg-white/5 border border-white/10 rounded-3xl p-6">
                <div className="flex items-center justify-between mb-6">
                  <button onClick={() => setCalendarMonth(m => m === 0 ? 11 : m - 1)} className="p-2 rounded-xl bg-white/10 hover:bg-white/20">
                    <ChevronLeft className="w-5 h-5" />
                  </button>
                  <h3 className="text-xl font-black uppercase text-[#D4F64B]">
                    {new Date(calendarYear, calendarMonth).toLocaleString('pt-BR', { month: 'long', year: 'numeric' })}
                  </h3>
                  <button onClick={() => setCalendarMonth(m => m === 11 ? 0 : m + 1)} className="p-2 rounded-xl bg-white/10 hover:bg-white/20">
                    <ChevronRight className="w-5 h-5" />
                  </button>
                </div>
                <div className="grid grid-cols-7 gap-2 text-center text-xs font-bold text-purple-300 mb-2">
                  {['Dom', 'Seg', 'Ter', 'Qua', 'Qui', 'Sex', 'Sáb'].map(d => <div key={d}>{d}</div>)}
                </div>
                <div className="grid grid-cols-7 gap-2">
                  {Array.from({ length: new Date(calendarYear, calendarMonth, 1).getDay() }).map((_, i) => (
                    <div key={'e' + i} className="h-16 rounded-xl bg-transparent" />
                  ))}
                  {Array.from({ length: new Date(calendarYear, calendarMonth + 1, 0).getDate() }).map((_, idx) => {
                    const day = idx + 1;
                    const dateStr = `${calendarYear}-${String(calendarMonth + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
                    const dayEvents = events.filter(ev => ev.date === dateStr);
                    return (
                      <div key={day} className={`h-16 sm:h-20 p-1.5 rounded-xl border ${dayEvents.length > 0 ? 'bg-[#D4F64B]/15 border-[#D4F64B]/50' : 'bg-white/5 border-white/10'}`}>
                        <div className="text-xs font-bold">{day}</div>
                        {dayEvents.length > 0 && (
                          <div className="mt-1 text-[10px] font-bold text-[#D4F64B] truncate">
                            {dayEvents.length} {dayEvents.length === 1 ? 'pagode' : 'pagodes'}
                          </div>
                        )}
                      </div>
                    );
                  })}
                </div>
              </div>
            )}

            {/* Vitrine de Casas e Grupos */}
            <section className="pt-4 space-y-4">
              <h2 className="text-xl font-black text-white">Casas & Grupos em Destaque</h2>
              <div className="flex gap-3 overflow-x-auto pb-2">
                {groups.map(g => (
                  <button
                    key={g.id}
                    onClick={() => setSelectedEntity({ type: 'group', data: g })}
                    className="shrink-0 w-36 bg-white/10 border border-white/15 rounded-2xl p-3 text-center hover:border-[#D4F64B] transition"
                  >
                    <img src={g.photo} alt={g.name} className="w-16 h-16 rounded-full object-cover mx-auto border-2 border-[#D4F64B]" />
                    <div className="font-bold text-xs mt-2 truncate">{g.name}</div>
                    <div className="text-[10px] text-purple-300">{g.city}</div>
                  </button>
                ))}
              </div>
            </section>
          </div>
        )}

        {/* === ABA 2: PAGODE PERTO DE MIM (GPS & MAPA) === */}
        {activeTab === 'perto' && (
          <div className="space-y-6">
            <div className="bg-gradient-to-br from-[#3D0975] to-[#1D023B] border border-[#D4F64B]/40 rounded-3xl p-6 text-center space-y-4">
              <Compass className="w-12 h-12 text-[#D4F64B] mx-auto" />
              <h2 className="text-2xl md:text-3xl font-black">Pagode Perto de Mim</h2>
              <p className="text-purple-200 max-w-lg mx-auto text-sm">
                Ative o GPS do seu celular ou navegador para encontrar os bares e eventos mais próximos de você em tempo real.
              </p>
              <button
                onClick={handleRequestGPS}
                disabled={gpsLoading}
                className="px-6 py-3.5 rounded-2xl bg-[#D4F64B] text-[#2C0556] font-black inline-flex items-center gap-2 shadow-xl hover:brightness-110 transition"
              >
                <Navigation className="w-5 h-5" />
                {gpsLoading ? 'Localizando...' : userLocation ? 'Atualizar Minha Localização' : 'Ativar GPS Agora'}
              </button>
              {gpsError && (
                <p className="text-xs text-amber-300 font-semibold flex items-center justify-center gap-1">
                  <AlertCircle className="w-4 h-4" /> {gpsError}
                </p>
              )}
            </div>

            {/* Mapa Interativo Visual da Grande Florianópolis */}
            <div className="bg-white/5 border border-white/10 rounded-3xl p-4">
              <div className="flex items-center justify-between mb-3 px-2">
                <span className="font-bold flex items-center gap-2 text-[#D4F64B]">
                  <MapIcon className="w-5 h-5" /> Mapa de Casas da Grande Floripa
                </span>
                <span className="text-xs text-purple-300">{venues.length} casas cadastradas</span>
              </div>
              <div className="relative h-64 rounded-2xl bg-[#1A0333] overflow-hidden border border-white/10 flex items-center justify-center">
                <svg viewBox="0 0 600 300" className="w-full h-full opacity-35">
                  <path d="M50,250 Q150,150 250,180 T450,100 T580,40" stroke="#D4F64B" strokeWidth="2" fill="none" strokeDasharray="6 6" />
                  <path d="M290,20 Q340,120 320,280" stroke="#9333EA" strokeWidth="36" fill="none" opacity="0.25" />
                </svg>
                {venues.map((v, idx) => {
                  const top = 15 + ((v.lat + 27.7) / 0.3) * 65;
                  const left = 15 + ((v.lng + 48.7) / 0.3) * 70;
                  return (
                    <button
                      key={v.id}
                      onClick={() => setSelectedEntity({ type: 'venue', data: v })}
                      style={{ top: `${Math.min(85, Math.max(12, top))}%`, left: `${Math.min(88, Math.max(10, left))}%` }}
                      className="absolute -translate-x-1/2 -translate-y-1/2 group"
                      title={v.name}
                    >
                      <div className="w-4 h-4 rounded-full bg-[#D4F64B] border-2 border-[#2C0556] shadow-lg group-hover:scale-125 transition" />
                      <span className="hidden group-hover:block absolute left-5 top-0 bg-white text-[#2C0556] text-[10px] font-black px-2 py-0.5 rounded shadow whitespace-nowrap z-20">
                        {v.name}
                      </span>
                    </button>
                  );
                })}
              </div>
            </div>

            {/* Lista ordenada por distância */}
            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              {venuesWithDistance.map(v => (
                <div key={v.id} className="bg-white text-[#2C0556] rounded-2xl p-4 flex gap-4 shadow-lg">
                  <img src={v.photo} alt={v.name} className="w-24 h-24 rounded-xl object-cover shrink-0" />
                  <div className="flex-1 min-w-0">
                    <div className="flex items-start justify-between gap-2">
                      <h3 className="font-black text-base truncate">{v.name}</h3>
                      {v.distance !== null && (
                        <span className="shrink-0 px-2.5 py-0.5 rounded-full bg-[#2C0556] text-[#D4F64B] text-xs font-extrabold">
                          {v.distance} km
                        </span>
                      )}
                    </div>
                    <div className="text-xs font-bold text-purple-700 mt-0.5">{v.region}</div>
                    <div className="text-xs text-gray-600 mt-1 line-clamp-1">{v.address}</div>
                    <div className="flex gap-2 mt-3">
                      <a
                        href={`https://www.google.com/maps/dir/?api=1&destination=${v.lat},${v.lng}`}
                        target="_blank" rel="noreferrer"
                        className="px-3 py-1.5 rounded-lg bg-[#D4F64B] text-[#2C0556] font-extrabold text-xs flex items-center gap-1"
                      >
                        <Navigation className="w-3.5 h-3.5" /> Google Maps
                      </a>
                      <a
                        href={`https://waze.com/ul?ll=${v.lat},${v.lng}&navigate=yes`}
                        target="_blank" rel="noreferrer"
                        className="px-3 py-1.5 rounded-lg bg-purple-100 text-[#2C0556] font-bold text-xs flex items-center gap-1"
                      >
                        <ExternalLink className="w-3.5 h-3.5" /> Waze
                      </a>
                    </div>
                  </div>
                </div>
              ))}
            </div>
          </div>
        )}

        {/* === ABA 3: COMUNIDADE & FÓRUM === */}
        {activeTab === 'comunidade' && (
          <div className="space-y-6 max-w-4xl mx-auto">
            <div className="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
              <div>
                <h2 className="text-2xl font-black text-[#D4F64B]">Comunidade & Fórum</h2>
                <p className="text-sm text-purple-200">Troque dicas, poste fotos dos rolês e faça resenha com a galera.</p>
              </div>
              <button
                onClick={() => user ? setShowCreatePostModal(true) : setShowAuthModal(true)}
                className="px-5 py-3 rounded-2xl bg-[#D4F64B] text-[#2C0556] font-extrabold flex items-center justify-center gap-2"
              >
                <Plus className="w-5 h-5" /> Novo Tópico / Foto
              </button>
            </div>

            <div className="flex gap-2 overflow-x-auto pb-1">
              {['Todas', ...CATEGORIAS_FORUM].map(cat => (
                <button
                  key={cat}
                  onClick={() => setForumCategory(cat)}
                  className={`shrink-0 px-4 py-1.5 rounded-full text-xs font-bold ${forumCategory === cat ? 'bg-[#D4F64B] text-[#2C0556]' : 'bg-white/10 text-purple-100'}`}
                >
                  {cat}
                </button>
              ))}
            </div>

            <div className="space-y-4">
              {posts
                .filter(p => forumCategory === 'Todas' || p.category === forumCategory)
                .map(post => {
                  const liked = (post.likes || []).includes(user?.uid);
                  return (
                    <div key={post.id} className="bg-white/5 border border-white/10 rounded-3xl p-5 space-y-3">
                      <div className="flex items-center justify-between">
                        <div className="flex items-center gap-2.5">
                          <div className="w-9 h-9 rounded-full bg-[#D4F64B] text-[#2C0556] font-black flex items-center justify-center">
                            {post.authorName?.[0] || 'P'}
                          </div>
                          <div>
                            <div className="font-bold text-sm">{post.authorName}</div>
                            <div className="text-[11px] text-[#D4F64B] font-semibold">{post.category}</div>
                          </div>
                        </div>
                      </div>
                      <h3 className="text-lg font-extrabold">{post.title}</h3>
                      <p className="text-sm text-purple-100 leading-relaxed">{post.body}</p>
                      {post.photo && (
                        <img src={post.photo} alt={post.title} className="w-full max-h-80 object-cover rounded-2xl" />
                      )}
                      <div className="flex items-center gap-4 pt-2 border-t border-white/10">
                        <button onClick={() => handleLikePost(post.id)} className={`flex items-center gap-1.5 text-sm font-bold ${liked ? 'text-[#D4F64B]' : 'text-purple-200'}`}>
                          <Heart className={`w-4 h-4 ${liked ? 'fill-current' : ''}`} /> {(post.likes || []).length}
                        </button>
                        <span className="flex items-center gap-1.5 text-sm font-bold text-purple-200">
                          <MessageSquare className="w-4 h-4" /> {(post.comments || []).length}
                        </span>
                      </div>
                      {/* Comentários */}
                      <div className="space-y-2 pt-2">
                        {(post.comments || []).map(c => (
                          <div key={c.id} className="bg-white/5 rounded-xl px-3 py-2 text-xs">
                            <span className="font-bold text-[#D4F64B]">{c.authorName}: </span>
                            <span className="text-purple-100">{c.text}</span>
                          </div>
                        ))}
                        <div className="flex gap-2">
                          <input
                            type="text"
                            placeholder="Escreva um comentário..."
                            value={commentInputs[post.id] || ''}
                            onChange={e => setCommentInputs(prev => ({ ...prev, [post.id]: e.target.value }))}
                            className="flex-1 px-3 py-2 rounded-xl bg-white/10 border border-white/15 text-xs text-white placeholder-purple-300"
                          />
                          <button onClick={() => handleAddComment(post.id)} className="p-2 rounded-xl bg-[#D4F64B] text-[#2C0556]">
                            <Send className="w-4 h-4" />
                          </button>
                        </div>
                      </div>
                    </div>
                  );
                })}
            </div>
          </div>
        )}

        {/* === ABA 4: PRÊMIO DESTAQUES === */}
        {activeTab === 'premio' && (
          <div className="space-y-6 max-w-4xl mx-auto">
            <div className="text-center space-y-2 py-4">
              <Trophy className="w-12 h-12 text-[#D4F64B] mx-auto" />
              <h2 className="text-3xl font-black">Prêmio Destaques <span className="text-[#D4F64B]">Pagode IN Floripa</span></h2>
              <p className="text-sm text-purple-200 max-w-xl mx-auto">
                Escolha seus favoritos em cada categoria (1 voto por usuário). Veja as parciais em tempo real!
              </p>
            </div>
            <div className="grid grid-cols-1 md:grid-cols-2 gap-5">
              {CATEGORIAS_PREMIO.map(cat => {
                const nominees = awardData[cat.id] || [];
                const totalVotes = nominees.reduce((sum, n) => sum + n.votes, 0) || 1;
                const votedId = userVotes[cat.id];
                return (
                  <div key={cat.id} className="bg-white/5 border border-white/15 rounded-3xl p-5 space-y-4">
                    <div>
                      <h3 className="text-lg font-black text-[#D4F64B]">{cat.nome}</h3>
                      <p className="text-xs text-purple-200">{cat.desc}</p>
                    </div>
                    <div className="space-y-3">
                      {nominees.map(n => {
                        const pct = Math.round((n.votes / totalVotes) * 100);
                        const isMine = votedId === n.id;
                        return (
                          <button
                            key={n.id}
                            onClick={() => handleVote(cat.id, n.id)}
                            className={`w-full text-left p-3 rounded-2xl border transition relative overflow-hidden ${
                              isMine ? 'border-[#D4F64B] bg-[#D4F64B]/15' : 'border-white/10 bg-white/5 hover:border-white/30'
                            }`}
                          >
                            <div className="flex justify-between items-center text-sm font-bold relative z-10">
                              <span className="flex items-center gap-2">
                                {isMine && <CheckCircle className="w-4 h-4 text-[#D4F64B]" />}
                                {n.name}
                              </span>
                              <span className="text-[#D4F64B] font-black">{pct}%</span>
                            </div>
                            <div className="h-2 bg-white/10 rounded-full mt-2 overflow-hidden relative z-10">
                              <div className="h-full bg-[#D4F64B] rounded-full transition-all duration-500" style={{ width: `${pct}%` }} />
                            </div>
                            <div className="text-[10px] text-purple-300 mt-1">{n.votes} votos</div>
                          </button>
                        );
                      })}
                    </div>
                  </div>
                );
              })}
            </div>
          </div>
        )}

        {/* === ABA 5: PLAYLIST SPOTIFY === */}
        {activeTab === 'spotify' && (
          <div className="max-w-3xl mx-auto space-y-6">
            <div className="text-center">
              <Music className="w-10 h-10 text-[#D4F64B] mx-auto mb-2" />
              <h2 className="text-2xl font-black">Esquenta Oficial no Spotify</h2>
              <p className="text-sm text-purple-200">Os maiores sucessos do pagode e do samba para entrar no clima antes do rolê.</p>
            </div>
            <div className="rounded-3xl overflow-hidden border border-white/15 bg-black shadow-2xl">
              <iframe
                title="Spotify Pagode in Floripa"
                src="https://open.spotify.com/embed/playlist/37i9dQZF1DX6z20IXmBjWI?utm_source=generator&theme=0"
                width="100%"
                height="450"
                frameBorder="0"
                allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
                loading="lazy"
              />
            </div>
          </div>
        )}

        {/* === ABA 6: ANUNCIE AQUI === */}
        {activeTab === 'anunciar' && (
          <div className="max-w-4xl mx-auto space-y-6">
            <div className="text-center">
              <Megaphone className="w-10 h-10 text-[#D4F64B] mx-auto mb-2" />
              <h2 className="text-3xl font-black">Anuncie no <span className="text-[#D4F64B]">Pagode in Floripa</span></h2>
              <p className="text-sm text-purple-200">Coloque sua casa, evento ou grupo na frente de milhares de apaixonados por pagode na Grande Floripa.</p>
            </div>
            <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
              {[
                { name: 'Plano Básico', price: 'R$ 149/mês', perks: ['Destaque na Agenda', 'Perfil verificado', 'Link direto WhatsApp'] },
                { name: 'Plano Destaque', price: 'R$ 299/mês', perks: ['Banner no topo do app', '1 Post nos Stories @pagodeinfloripa', 'Notificação Push para seguidores'], hot: true },
                { name: 'Plano Master', price: 'R$ 499/mês', perks: ['Selo Ouro na plataforma', 'Cobertura em eventos', 'Prioridade máxima no GPS'] }
              ].map(p => (
                <div key={p.name} className={`rounded-3xl p-6 border flex flex-col justify-between ${p.hot ? 'bg-[#D4F64B] text-[#2C0556] border-[#D4F64B]' : 'bg-white/5 border-white/15 text-white'}`}>
                  <div>
                    <h3 className="font-black text-xl">{p.name}</h3>
                    <div className="text-3xl font-black my-3">{p.price}</div>
                    <ul className="space-y-2 text-sm font-semibold">
                      {p.perks.map(pk => <li key={pk} className="flex items-center gap-2"><Check className="w-4 h-4 shrink-0" /> {pk}</li>)}
                    </ul>
                  </div>
                  <button
                    onClick={() => showToast('Nossa equipe comercial entrará em contato!')}
                    className={`w-full mt-6 py-3 rounded-xl font-extrabold ${p.hot ? 'bg-[#2C0556] text-[#D4F64B]' : 'bg-[#D4F64B] text-[#2C0556]'}`}
                  >
                    Quero este plano
                  </button>
                </div>
              ))}
            </div>
          </div>
        )}

        {/* === ABA 7: ADMIN === */}
        {activeTab === 'admin' && (
          <div className="max-w-4xl mx-auto space-y-6">
            <div className="flex items-center gap-3">
              <Shield className="w-8 h-8 text-[#D4F64B]" />
              <h2 className="text-2xl font-black">Painel do Administrador</h2>
            </div>
            <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
              <div className="bg-white/5 border border-white/10 rounded-2xl p-4"><div className="text-2xl font-black text-[#D4F64B]">{events.length}</div><div className="text-xs text-purple-200">Eventos</div></div>
              <div className="bg-white/5 border border-white/10 rounded-2xl p-4"><div className="text-2xl font-black text-[#D4F64B]">{venues.length}</div><div className="text-xs text-purple-200">Casas</div></div>
              <div className="bg-white/5 border border-white/10 rounded-2xl p-4"><div className="text-2xl font-black text-[#D4F64B]">{groups.length}</div><div className="text-xs text-purple-200">Grupos</div></div>
              <div className="bg-white/5 border border-white/10 rounded-2xl p-4"><div className="text-2xl font-black text-[#D4F64B]">{posts.length}</div><div className="text-xs text-purple-200">Tópicos</div></div>
            </div>
            <div className="bg-white/5 border border-white/10 rounded-3xl p-5 space-y-3">
              <h3 className="font-bold text-[#D4F64B]">Aprovação e Gestão de Eventos</h3>
              {events.map(ev => (
                <div key={ev.id} className="flex flex-wrap items-center justify-between gap-3 p-3 rounded-xl bg-white/5 border border-white/10">
                  <div>
                    <div className="font-bold text-sm">{ev.title} <span className={`ml-2 text-[10px] px-2 py-0.5 rounded-full ${ev.status === 'pending' ? 'bg-amber-400 text-black' : 'bg-green-400 text-black'}`}>{ev.status === 'pending' ? 'Pendente' : 'Publicado'}</span></div>
                    <div className="text-xs text-purple-300">{ev.venueName} • {formatDateBR(ev.date)} às {ev.time}</div>
                  </div>
                  <div className="flex gap-2">
                    {ev.status === 'pending' && (
                      <button onClick={() => handleApproveEvent(ev.id)} className="px-3 py-1.5 rounded-lg bg-[#D4F64B] text-[#2C0556] font-bold text-xs">Aprovar</button>
                    )}
                    <button onClick={() => handleDeleteEvent(ev.id)} className="p-1.5 rounded-lg bg-red-500/20 text-red-300 hover:bg-red-500/40">
                      <Trash2 className="w-4 h-4" />
                    </button>
                  </div>
                </div>
              ))}
            </div>
          </div>
        )}

        {/* === ABA 8: PERFIL === */}
        {activeTab === 'perfil' && (
          <div className="max-w-xl mx-auto bg-white/5 border border-white/15 rounded-3xl p-6 text-center space-y-4">
            <div className="w-20 h-20 rounded-full bg-[#D4F64B] text-[#2C0556] font-black text-3xl flex items-center justify-center mx-auto">
              {userProfile?.name?.[0] || 'P'}
            </div>
            <div>
              <h2 className="text-2xl font-black">{userProfile?.name || 'Fã do Pagode'}</h2>
              <p className="text-sm text-purple-200">{userProfile?.email || 'Visitante'}</p>
              <span className="inline-block mt-2 px-3 py-1 rounded-full bg-[#D4F64B]/20 text-[#D4F64B] text-xs font-bold uppercase">
                {userProfile?.type === 'venue' ? 'Estabelecimento' : userProfile?.type === 'group' ? 'Grupo / Artista' : 'Baladeiro'}
              </span>
            </div>
            <div className="flex justify-center gap-3 pt-4">
              <button onClick={() => setShowCreateEventModal(true)} className="px-4 py-2.5 rounded-xl bg-[#D4F64B] text-[#2C0556] font-bold text-sm">
                Cadastrar Evento
              </button>
              <button
                onClick={() => { signOut(auth); setActiveTab('agenda'); showToast('Você saiu da conta.'); }}
                className="px-4 py-2.5 rounded-xl bg-white/10 text-white font-bold text-sm flex items-center gap-1.5"
              >
                <LogOut className="w-4 h-4" /> Sair
              </button>
            </div>
          </div>
        )}
      </main>

      {/* MODAL DE PERFIL PÚBLICO (CASA / GRUPO) */}
      {selectedEntity && (
        <div className="fixed inset-0 z-50 bg-black/75 backdrop-blur-sm flex items-center justify-center p-4">
          <div className="bg-[#2C0556] border border-[#D4F64B]/40 rounded-3xl w-full max-w-md overflow-hidden shadow-2xl">
            <div className="relative h-48">
              <img src={selectedEntity.data.photo} alt={selectedEntity.data.name} className="w-full h-full object-cover" />
              <button onClick={() => setSelectedEntity(null)} className="absolute top-3 right-3 p-2 rounded-full bg-black/50 text-white"><X className="w-5 h-5" /></button>
            </div>
            <div className="p-5 space-y-3">
              <h3 className="text-2xl font-black text-[#D4F64B]">{selectedEntity.data.name}</h3>
              <p className="text-sm text-purple-100">{selectedEntity.data.desc}</p>
              <div className="text-xs text-purple-300 space-y-1">
                <div>Instagram: <b className="text-white">{selectedEntity.data.instagram}</b></div>
                {selectedEntity.data.region && <div>Região: <b className="text-white">{selectedEntity.data.region}</b></div>}
                {selectedEntity.data.hours && <div>Horário: <b className="text-white">{selectedEntity.data.hours}</b></div>}
                {selectedEntity.data.members && <div>Integrantes: <b className="text-white">{selectedEntity.data.members}</b></div>}
              </div>
              <div className="flex gap-2 pt-2">
                <button
                  onClick={() => handleToggleFollow(selectedEntity.type, selectedEntity.data)}
                  className="flex-1 py-2.5 rounded-xl bg-[#D4F64B] text-[#2C0556] font-extrabold text-sm"
                >
                  {(selectedEntity.data.followers || []).includes(user?.uid) ? 'Seguindo ✓' : 'Seguir'} ({(selectedEntity.data.followers || []).length})
                </button>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* RODAPÉ */}
      <footer className="max-w-7xl mx-auto px-4 mt-12 pt-6 border-t border-white/10 text-center text-xs text-purple-300 space-y-2">
        <div className="flex items-center justify-center gap-2 text-[#D4F64B] font-bold">
          <Instagram className="w-4 h-4" /> @pagodeinfloripa
        </div>
        <p>© 2026 Pagode in Floripa • A plataforma oficial do pagode e samba da Grande Florianópolis - SC.</p>
      </footer>

      {/* BARRA INFERIOR MOBILE */}
      <nav className="lg:hidden fixed bottom-0 left-0 right-0 z-40 bg-[#1F033D]/95 backdrop-blur-lg border-t border-white/15 px-2 py-2 flex justify-around">
        {[
          { id: 'agenda', label: 'Agenda', icon: Calendar },
          { id: 'perto', label: 'Perto', icon: Compass },
          { id: 'comunidade', label: 'Fórum', icon: MessageSquare },
          { id: 'premio', label: 'Prêmio', icon: Trophy },
          { id: 'perfil', label: 'Perfil', icon: User }
        ].map(item => (
          <button
            key={item.id}
            onClick={() => setActiveTab(item.id)}
            className={`flex flex-col items-center gap-1 px-3 py-1 rounded-xl transition ${
              activeTab === item.id ? 'text-[#D4F64B]' : 'text-purple-300'
            }`}
          >
            <item.icon className="w-5 h-5" />
            <span className="text-[10px] font-bold">{item.label}</span>
          </button>
        ))}
      </nav>

      {/* MODAIS */}
      {showAuthModal && <AuthModal />}
      {showCreateEventModal && <CreateEventModal />}
      {showCreatePostModal && <CreatePostModal />}
    </div>
  );
}
