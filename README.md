import streamlit as st
import sqlite3

# Page setup for a mobile look
st.set_page_config(page_title="Football DB", page_icon="⚽", layout="centered")

# --- DATABASE ENGINE ---
def get_connection():
    # Using :memory: makes it fast and requires no extra files on the server
    conn = sqlite3.connect(":memory:", check_same_thread=False)
    cursor = conn.cursor()
    
    # Create Tables
    cursor.execute("CREATE TABLE players(name, country, position, club, past, goals, assists)")
    cursor.execute("CREATE TABLE fixtures(date, comp, teamA, teamB, venue)")
    
    # 1. ALL PLAYERS DATA (Your complete list)
    players_data = [
        ["Messi","Argentina","Forward","Inter Miami","Barcelona PSG",820,350],
        ["Cristiano Ronaldo","Portugal","Forward","Al Nassr","Man United Real Madrid Juventus",850,220],
        ["Neymar","Brazil","Forward","Al Hilal","Barcelona PSG Santos",450,210],
        ["Mbappe","France","Forward","Real Madrid","PSG Monaco",300,120],
        ["Haaland","Norway","Striker","Man City","Dortmund Salzburg",250,60],
        ["Salah","Egypt","Forward","Liverpool","Roma Chelsea Basel",220,95],
        ["Kane","England","Striker","Bayern Munich","Tottenham",280,60],
        ["Son","South Korea","Winger","Tottenham","Leverkusen Hamburg",160,85],
        ["Lewandowski","Poland","Striker","Barcelona","Bayern Dortmund",600,150],
        ["Benzema","France","Striker","Al Ittihad","Real Madrid Lyon",450,120],
        ["Pele","Brazil","Forward","Retired","Santos Cosmos",1280,300],
        ["Maradona","Argentina","Forward","Retired","Boca Napoli Barcelona",345,160],
        ["Zidane","France","Midfielder","Retired","Juventus Real Madrid",125,130],
        ["Ter Stegen","Germany","Goalkeeper","Barcelona","Monchengladbach",0,0],
        ["Araujo","Uruguay","Defender","Barcelona","Boston River",20,8],
        ["Kounde","France","Defender","Barcelona","Sevilla Bordeaux",18,10],
        ["Christensen","Denmark","Defender","Barcelona","Chelsea",15,5],
        ["Balde","Spain","Defender","Barcelona","Barcelona B",10,20],
        ["Pedri","Spain","Midfielder","Barcelona","Las Palmas",40,60],
        ["Frenkie de Jong","Netherlands","Midfielder","Barcelona","Ajax",50,70],
        ["Gavi","Spain","Midfielder","Barcelona","Barcelona B",25,35],
        ["Ferran Torres","Spain","Forward","Barcelona","Man City Valencia",90,45],
        ["Raphinha","Brazil","Winger","Barcelona","Leeds Rennes",80,50],
        ["Lamine Yamal","Spain","Winger","Barcelona","La Masia",20,30],
        ["Courtois","Belgium","Goalkeeper","Real Madrid","Chelsea Atletico",0,0],
        ["Carvajal","Spain","Defender","Real Madrid","Leverkusen",15,60],
        ["Militao","Brazil","Defender","Real Madrid","Porto Sao Paulo",20,5],
        ["Alaba","Austria","Defender","Real Madrid","Bayern Munich",40,60],
        ["Mendy","France","Defender","Real Madrid","Lyon",15,20],
        ["Bellingham","England","Midfielder","Real Madrid","Dortmund Birmingham",90,55],
        ["Valverde","Uruguay","Midfielder","Real Madrid","Penarol",60,50],
        ["Tchouameni","France","Midfielder","Real Madrid","Monaco Bordeaux",25,20],
        ["Camavinga","France","Midfielder","Real Madrid","Rennes",20,25],
        ["Vinicius Junior","Brazil","Forward","Real Madrid","Flamengo",150,90],
        ["Rodrygo","Brazil","Forward","Real Madrid","Santos",110,60],
        ["Alisson","Brazil","Goalkeeper","Liverpool","Roma Internacional",0,0],
        ["Van Dijk","Netherlands","Defender","Liverpool","Southampton Celtic",40,15],
        ["Konate","France","Defender","Liverpool","Leipzig Sochaux",15,5],
        ["Robertson","Scotland","Defender","Liverpool","Hull Dundee",10,60],
        ["Alexander-Arnold","England","Defender","Liverpool","Academy",20,90],
        ["Mac Allister","Argentina","Midfielder","Liverpool","Brighton Boca",45,35],
        ["Szoboszlai","Hungary","Midfielder","Liverpool","Leipzig Salzburg",60,40],
        ["Curtis Jones","England","Midfielder","Liverpool","Academy",20,20],
        ["Luis Diaz","Colombia","Winger","Liverpool","Porto Junior",70,40],
        ["Darwin Nunez","Uruguay","Striker","Liverpool","Benfica Almeria",120,30],
        ["Diogo Jota","Portugal","Forward","Liverpool","Wolves Porto",110,35],
        ["Donnarumma","Italy","Goalkeeper","PSG","AC Milan",0,0],
        ["Hakimi","Morocco","Defender","PSG","Inter Dortmund Real Madrid",30,70],
        ["Marquinhos","Brazil","Defender","PSG","Roma Corinthians",35,10],
        ["Kimpembe","France","Defender","PSG","Academy",10,5],
        ["Lucas Hernandez","France","Defender","PSG","Bayern Atletico",20,10],
        ["Nuno Mendes","Portugal","Defender","PSG","Sporting",10,25],
        ["Vitinha","Portugal","Midfielder","PSG","Porto Wolves",25,35],
        ["Fabian Ruiz","Spain","Midfielder","PSG","Napoli Betis",35,25],
        ["Dembele","France","Winger","PSG","Barcelona Dortmund Rennes",100,90],
        ["Kolo Muani","France","Striker","PSG","Frankfurt Nantes",80,25],
        ["Barcola","France","Forward","PSG","Lyon",35,20],
    ]
    cursor.executemany("INSERT INTO players VALUES (?,?,?,?,?,?,?)", players_data)

    # 2. FIXTURES DATA
    fixtures_data = [
        ["2026-03-27","Friendly","England","Brazil","Wembley"],
        ["2026-06-13","World Cup","France","Germany","MetLife"],
        ["2026-06-17","World Cup","Argentina","Spain","Camp Nou"],
        ["2026-08-12","Super Cup","UCL Winner","UEL Winner","Red Bull Arena"]
    ]
    cursor.executemany("INSERT INTO fixtures VALUES (?,?,?,?,?)", fixtures_data)
    
    conn.commit()
    return conn

# Cache the database connection so it doesn't reload every click
if 'conn' not in st.session_state:
    st.session_state.conn = get_connection()

# --- APP UI ---
st.title("⚽ Football Offline App")
st.markdown("---")

search_query = st.text_input("Search Player, Club, or Country", placeholder="e.g. Pedri, Real Madrid, Brazil").strip().lower()

if search_query:
    cursor = st.session_state.conn.cursor()
    
    # 1. PLAYER SEARCH
    cursor.execute("""
        SELECT * FROM players 
        WHERE LOWER(name) LIKE ? OR LOWER(club) LIKE ? OR LOWER(country) LIKE ?
    """, (f'%{search_query}%', f'%{search_query}%', f'%{search_query}%'))
    players = cursor.fetchall()
    
    # 2. FIXTURE SEARCH
    cursor.execute("""
        SELECT * FROM fixtures 
        WHERE LOWER(teamA) LIKE ? OR LOWER(teamB) LIKE ?
    """, (f'%{search_query}%', f'%{search_query}%'))
    fixtures = cursor.fetchall()

    if players:
        st.header("👤 Player Profiles")
        for p in players:
            with st.expander(f"**{p[0]}** - {p[3]}"):
                col1, col2 = st.columns(2)
                with col1:
                    st.write(f"🌍 **Country:** {p[1]}")
                    st.write(f"🏃 **Position:** {p[2]}")
                    st.write(f"🕒 **Past Clubs:** {p[4]}")
                with col2:
                    st.metric("Goals", p[5])
                    st.metric("Assists", p[6])

    if fixtures:
        st.header("📅 Upcoming Matches")
        for f in fixtures:
            st.info(f"**{f[2]} vs {f[3]}**\n\n📅 {f[0]} | 🏆 {f[1]}\n\n📍 {f[4]}")

    if not players and not fixtures:
        st.warning("No results found. Try searching for a different name or club.")
else:
    st.info("👋 Enter a name above to see stats and match schedules!")
    
